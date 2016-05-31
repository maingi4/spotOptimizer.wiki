Get the Project
---------------

Clone the git repository or download the zip file.

Hosting Options
---------------

There are two ways you can host the API:

1.  Self hosted, the simplest option if you have a server handy to host such things, the startup file for this is server.js, the rest is regular, I will not dwelve into the how’s of this topic.

2.  Lambda function with API gateway hosted, cheap, cost approaches to zero, infinitely scalable by nature without maintenance, complicated initial setup.

Getting the Right Access Key and Secret
---------------------------------------

The API will use access key and secret to call the API’s that it needs, we didn’t use a role here as we want this one API to be able to configure auto scale groups across our AWS accounts, if you don’t have multiple, you’ll probably have them later.

The following policy needs to be attached to the IAM user whose keys we will be using:
```javascript
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1463578835000",
      "Effect": "Allow",
      "Action": [
        "autoscaling:DeleteScheduledAction",
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeLoadBalancers",
        "autoscaling:DescribeScheduledActions",
        "autoscaling:EnableMetricsCollection",
        "autoscaling:PutScheduledUpdateGroupAction"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "Stmt1463579005000",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:GetMetricStatistics"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
```
The “EnableMetricsCollection” permission above is optional, in case the auto scale group that you are targeting doesn’t have the desired metrics enabled by this API, it will enable it for you, you can leave this off if you don’t like it, and it won’t break the API in the happy path.

Creating the Lambda Package for the API
---------------------------------------

In the project code that you downloaded / cloned, open the folder “SpotServerOptimizer.Service.AWS” and zip its contents. *Open the zip file and make sure Lambda.js is at its root,* you can exclude all .ts files, proj files etc, although it doesn’t matter, so I don’t really do that, doesn’t make much of a difference.

Creating the Lambda Function
----------------------------

1.  Login to the AWS Mgmt console, make sure you have all rights on Lambda.

2.  Go to the lambda service screen.

3.  Click on “Create a Lambda function”.

4.  In the “Select Blueprint” screen, click on “Skip” at the bottom right of the screen, you should see the “Configure function” screen now.

5.  Type in the function name, in this example we’ll make the name as “SpotOptimizerAPI”, type in whatever description you want or leave it blank.

6.  Select Node.JS 4.3 as the runtime.

7.  Select the “Upload a .ZIP file” radio button.

8.  Click the “Upload” button and select the package that you had made in the previous section.

9.  Put in “Lambda.handler” in the “Handler” textbox.

10. Select the Lambda basic execution role, if you don’t have one, you can create it right there, make sure you have the rights to create that role.

11. In “Advance Settings”, select the memory as 128MB, the function uses max of around 55 MB (Conversative figure, it uses less).

12. Put the timeout to 30 seconds, the function will generally complete in about 5-6 seconds, there are retries sometimes and it may take more.

13. No VPC is needed for this function.

14. Click on next and review what’s there.

15. Click on “Create Function”.

16. On the function detail screen that should have opened up, click the Actions button to see the list of actions near the top left of the screen and click on “Configure Test Event”.

17. Put a JSON like so in there:
```javascript
    {
        "region": "<the aws region that you are targeting>", //e.g. us-east-1
        "onDemandAutoScaleGroup": "<on demand auto scale group name>",
        "spotAutoScaleGroup": "<spot auto scale group name>",
        "numberOfDaysBackToConsider": 3,
        "awsAccessKeyId": "<your key>", //see aws policy doc (in this folder) for the permissions required in the key.
        "awsSecretAccessKey": "<key's secret>",
        "maxSpotPerHour": 20, //some sane limit
        "scalesOn": {
            "cpu": {
                "upperThresholdPercent": 60, //see the on demand auto scale group's scaling policy for this. 
                "scalesWhenGreaterThanThresholdForSecs": 300 //see the on demand auto scale group's scaling policy for this. 
            }
        }
    };
```

18.  Put in the correct AWS access key and secret, this key must have an appropriate policy attached to it, and a sample policy doc is in this document in the previous section.

19.  Click on “Save and Test”.

20.  Scroll down to the bottom of the page in the same screen to see the test results, if you see a JSON depicting schedules, you are done, if you see errors, look at its details, if the inner most error says something like “Rate Exceeded”, then you are fine, just run it again, your account has a lower threshold of rate at which AWS API can be called, just hit it twice or thrice and you should see success, the scheduler that we’ll make to call this function will do retries on its own.

> The API needs metric data for "GroupDesiredCapacity" of the auto scale groups, both on demand and spot ones. The latter data is required minimum for the number of days that you have defined in the request to look back to, e.g. if you tell the API to look back till 3 days to compute spot schedules, it will need data for 3 days. In case you just enabled this metric, you will have to wait for 3 days before you can do anything else with this API. You will get an error stating something like "Not enough data" when this happens. The API will enable this metric for you if you pasted the default policy doc mentioned in the previous topic.

Now you have the Lambda function ready, next up is setting up the API gateway. 

Setting up the API Gateway
--------------------------

Before we start on this, you need an API gateway only if you have multiple AWS accounts to manage and wish this service to be in only one as I did, if not you can directly schedule this function to run via cloud watch events, simply skip to that section of this document.

Steps:

1.  Open the AWS mgmt. console and go to the API Gateway service page. Make sure you have all the rights needed to create and deploy an API here.

2.  Click on “Create API”.

Click on “Import from Swagger” and paste this JSON there:
```javascript
{
  "swagger": "2.0",
  "info": {
    "version": "2016-05-31T11:10:20Z",
    "title": "spotOptimizerAPI"
  },
  "host": "",
  "basePath": "/prod",
  "schemes": [
    "https"
  ],
  "paths": {
    "/": {
      "post": {
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "in": "body",
            "name": "spotOptimizationRequest",
            "required": true,
            "schema": {
              "$ref": "#/definitions/spotOptimizationRequest"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "200 response",
            "schema": {
              "$ref": "#/definitions/spotOptimizationResponse"
            }
          },
          "400": {
            "description": "400 response"
          },
          "500": {
            "description": "500 response"
          }
        },
        "security": [
          {
            "api_key": []
          }
        ],
        "x-amazon-apigateway-integration": {
          "responses": {
            ".*\"httpStatusCode\\\":500.*": {
              "statusCode": "500",
              "responseTemplates": {
                "application/json": "#set ($wrapBody = $util.parseJson($input.path('$.errorMessage')))\n$wrapBody.payload"
              }
            },
            "default": {
              "statusCode": "200"
            },
            ".*\"httpStatusCode\\\":400.*": {
              "statusCode": "400",
              "responseTemplates": {
                "application/json": "#set ($wrapBody = $util.parseJson($input.path('$.errorMessage')))\n$wrapBody.payload"
              }
            }
          },
          "uri": "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:261754163789:function:spotOptimizer/invocations",
          "passthroughBehavior": "when_no_match",
          "httpMethod": "POST",
          "type": "aws"
        }
      }
    }
  },
  "securityDefinitions": {
    "api_key": {
      "type": "apiKey",
      "name": "x-api-key",
      "in": "header"
    }
  },
  "definitions": {
    "spotOptimizationResponse": {
      "type": "object",
      "required": [
        "avgPrevSchedule",
        "newOverallSchedule",
        "newSpotSchedule"
      ],
      "properties": {
        "avgPrevSchedule": {
          "type": "object",
          "properties": {
            "nine": {
              "type": "integer"
            },
            "fifteen": {
              "type": "integer"
            },
            "six": {
              "type": "integer"
            },
            "nineteen": {
              "type": "integer"
            },
            "twentyOne": {
              "type": "integer"
            },
            "one": {
              "type": "integer"
            },
            "eighteen": {
              "type": "integer"
            },
            "twentyTwo": {
              "type": "integer"
            },
            "seven": {
              "type": "integer"
            },
            "two": {
              "type": "integer"
            },
            "three": {
              "type": "integer"
            },
            "thirteen": {
              "type": "integer"
            },
            "twentyThree": {
              "type": "integer"
            },
            "eight": {
              "type": "integer"
            },
            "fourteen": {
              "type": "integer"
            },
            "zero": {
              "type": "integer"
            },
            "four": {
              "type": "integer"
            },
            "sixteen": {
              "type": "integer"
            },
            "seventeen": {
              "type": "integer"
            },
            "twelve": {
              "type": "integer"
            },
            "eleven": {
              "type": "integer"
            },
            "ten": {
              "type": "integer"
            },
            "five": {
              "type": "integer"
            },
            "twenty": {
              "type": "integer"
            }
          }
        },
        "newOverallSchedule": {
          "type": "object",
          "properties": {
            "fifteen": {
              "type": "integer"
            },
            "nine": {
              "type": "integer"
            },
            "six": {
              "type": "integer"
            },
            "twentyOne": {
              "type": "integer"
            },
            "nineteen": {
              "type": "integer"
            },
            "one": {
              "type": "integer"
            },
            "twentyTwo": {
              "type": "integer"
            },
            "eighteen": {
              "type": "integer"
            },
            "seven": {
              "type": "integer"
            },
            "three": {
              "type": "integer"
            },
            "two": {
              "type": "integer"
            },
            "twentyThree": {
              "type": "integer"
            },
            "thirteen": {
              "type": "integer"
            },
            "fourteen": {
              "type": "integer"
            },
            "eight": {
              "type": "integer"
            },
            "zero": {
              "type": "integer"
            },
            "seventeen": {
              "type": "integer"
            },
            "sixteen": {
              "type": "integer"
            },
            "four": {
              "type": "integer"
            },
            "twelve": {
              "type": "integer"
            },
            "eleven": {
              "type": "integer"
            },
            "ten": {
              "type": "integer"
            },
            "five": {
              "type": "integer"
            },
            "twenty": {
              "type": "integer"
            }
          }
        },
        "newSpotSchedule": {
          "type": "object",
          "properties": {
            "nine": {
              "type": "integer"
            },
            "fifteen": {
              "type": "integer"
            },
            "six": {
              "type": "integer"
            },
            "nineteen": {
              "type": "integer"
            },
            "twentyOne": {
              "type": "integer"
            },
            "one": {
              "type": "integer"
            },
            "eighteen": {
              "type": "integer"
            },
            "twentyTwo": {
              "type": "integer"
            },
            "seven": {
              "type": "integer"
            },
            "two": {
              "type": "integer"
            },
            "three": {
              "type": "integer"
            },
            "thirteen": {
              "type": "integer"
            },
            "twentyThree": {
              "type": "integer"
            },
            "eight": {
              "type": "integer"
            },
            "fourteen": {
              "type": "integer"
            },
            "zero": {
              "type": "integer"
            },
            "four": {
              "type": "integer"
            },
            "sixteen": {
              "type": "integer"
            },
            "seventeen": {
              "type": "integer"
            },
            "twelve": {
              "type": "integer"
            },
            "eleven": {
              "type": "integer"
            },
            "ten": {
              "type": "integer"
            },
            "five": {
              "type": "integer"
            },
            "twenty": {
              "type": "integer"
            }
          }
        }
      }
    },
    "spotOptimizationRequest": {
      "type": "object",
      "required": [
        "awsAccessKeyId",
        "awsSecretAccessKey",
        "maxSpotPerHour",
        "onDemandAutoScaleGroup",
        "region",
        "scalesOn",
        "spotAutoScaleGroup"
      ],
      "properties": {
        "region": {
          "type": "string"
        },
        "onDemandAutoScaleGroup": {
          "type": "string"
        },
        "spotAutoScaleGroup": {
          "type": "string"
        },
        "numberOfDaysBackToConsider": {
          "type": "integer"
        },
        "awsAccessKeyId": {
          "type": "string"
        },
        "awsSecretAccessKey": {
          "type": "string"
        },
        "maxSpotPerHour": {
          "type": "integer"
        },
        "enableTrafficPrediction": {
          "type": "boolean"
        },
        "trafficPredictionLoadBalancerName": {
          "type": "string"
        },
        "scalesOn": {
          "type": "object",
          "properties": {
            "requestCount": {
              "type": "object",
              "properties": {
                "perServerThresholdPerMin": {
                  "type": "integer"
                }
              }
            },
            "cpu": {
              "type": "object",
              "properties": {
                "upperThresholdPercent": {
                  "type": "integer"
                },
                "scalesWhenGreaterThanThresholdForSecs": {
                  "type": "integer"
                }
              }
            }
          }
        }
      }
    }
  }
}
```
1.  Click on the API in the left pane.

2.  In the Action button select deploy API.

3.  For stage select “new stage” and type in prod in the stage name.

4.  Deploy the API, you will see a URL there, note it down somewhere.

5.  Go to API keys and create a key for the same and associate with this API and function “Post”.

6.  Make a “Post” request to this API, I use Fiddler’s compose to do this, you can download a chrome extension for this as well.

7.  Add these two header values to the request:

`Content-Type: application/json`

`x-api-key: <your api key value here>`

1.  In the request body, paste the test event body of the Lambda function test that you had created in the previous step.

2.  You should be good to go, in case the response is 403 forbidden and you have the API key setup properly, just wait for two minutes and try again, it takes them time to propogate these changes. In case you see a non-descriptive error like “internal server error”, this is a API gateway error, go to the resources section in your API, select the method “Post” and click on the “Test” icon, paste your request body there, run it and look through the logs generated there, you should find the issue. Make sure you deploy the API again if you make any changes.

Creating the Scheduler Lambda function
--------------------------------------

The scheduler function will invoke the API and has some retry functionalities, this will be a simple affair don’t worry.

1.  Go to Lambda screen and click on Create Function.

2.  Skip the blueprint screen.

3.  Type in a function name like “testScheduler” and make sure Node.JS 4x runtime is selected.

4.  Paste this JS inline:
```javascript
var https = require('https');

exports.handler = function (event, context, callback) {
    //var body = event; //uncomment this and comment the below line if passing body via cloud watch events (json input, useful for multiple applications with a single lambda function)
    var body = {
        "region": "<the aws region that you are targeting>", //e.g. us-east-1
        "onDemandAutoScaleGroup": "<on demand auto scale group name>",
        "spotAutoScaleGroup": "<spot auto scale group name>",
        "numberOfDaysBackToConsider": 3,
        "awsAccessKeyId": "<your key>", //see aws policy doc (in this folder) for the permissions required in the key.
        "awsSecretAccessKey": "<key's secret>",
        "maxSpotPerHour": 20, //some sane limit
        "scalesOn": {
            "cpu": {
                "upperThresholdPercent": 60, //see the on demand auto scale group's scaling policy for this. 
                "scalesWhenGreaterThanThresholdForSecs": 300 //see the on demand auto scale group's scaling policy for this. 
            }
        }
    };
    var baseUrl = '<base url of the api>';
    var url = "/prod"; //path of the gateway
    var apiKey = "<your api key for api gateway>";
    
    var post_data = JSON.stringify(body);
    
    var post_options = {
        host: baseUrl,
        port: '443',
        path: url,
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'x-api-key': apiKey
        }
    };
    
    var rateExceededMatcher = function (messages) {
        var i = messages.length;
        while (i--) {
            if (messages[i].indexOf('Rate exceeded') > -1) {
                return true;
            }
        }
        return false;
    };
    var attempt = 1;
    var caller = function () {
        var req = https.request(post_options, function (res) {
            res.setEncoding('utf8');
            res.on('data', function (rawBody) {
                if (res.statusCode == 200) {
                    callback(null, rawBody);
                    return;
                }
                var body = JSON.parse(rawBody);
                
                if (rateExceededMatcher(body.messages) && attempt <= 3) {
                    console.log("rate limit exceeded error detected, sleeping and retrying... this is attempt #" + attempt);
                    attempt++;
                    setTimeout(caller, 2000);
                    return;
                }
                console.log(rawBody);
                callback(rawBody);
            });
        });
        req.write(post_data);
        req.end();
    };
    
    caller();
};
```

1.  Do some filling in the JS there, you will see the items that you need to edit enclosed in fishmouths “&lt; &gt;” in the JS.

2.  If you have a single auto scale group to call just leave the body as whole there or uncomment the line above it (while commenting the body line) if you want to schedule for multiple auto scale groups from this single Lambda function, we’ll do this via CloudWatch events later.

3.  Select “Basic Execution rights” in the role, leave the handler textbox as its default.

4.  Select minimum memory, 128MB, put the timeout to 31 seconds (simply because the API function times out at 30).

5.  Leave VPC to “No VPC” and click on Next.

6.  Review and create the function.

7.  You should test this function now by configuring the test event from the Actions menu in the function detail screen.

Creating CloudWatch Events to Trigger the Scheduler / API
---------------------------------------------------------

Now if you decided to do away with creating the API, just make the API Lambda function (we called it spotOptimizerAPI in this guide) as the target in the steps below instead of the scheduler, they take the same input.

1.  Go to CloudWatch console window in the AWS mgmt. console.

2.  Click on “Events” in the left hand pane and then click on “Create Rule”.

3.  Select “Schedule” as the Event source.

4.  Put in the Cron expression or whatever schedule you like, the API should run at least once a day, running it more times won’t harm but might not benefit either. Cron expression example:

`30 06 * * ? * // runs it 6:30AM everyday UTC time.`

1.  Add Target as a Lambda Function.

2.  Put in your function name, this should be your Scheduler’s Lambda name, in case you skipped the API part put in the API Lambda function here.

3.  Click on Configure input and select “Constant (JSON Text)”.

4.  Paste in the request body, akin to the test event of the Lambda that you entered before.

5.  Click on Configure Details to go to the next screen.

6.  Type in a name (whatever).

7.  Make sure the enabled check box is checked.

8.  Clicking on Create Rule will create it and execute the rule immediately, after which it will execute at the schedule you prescribed.