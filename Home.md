Welcome to the lambdashim wiki!

Installed pyenv 3.6.1 https://github.com/pyenv/pyenv#basic-github-checkout

Installed pyenv virtualenv https://github.com/pyenv/pyenv-virtualenv/tree/e4d2c367ccc8e2f181060fbb85922455abea9a9f

Named directory venv36. Set lambdashim directory to use venv36 `pyenv local venv36`

Inside lambdashim directory venv36 ran `pip install awscli`

Configured adminuser profile with access ID & secret key. Region eu-west-1 (Ireland). Json. Set as default `export AWS_DEFAULT_PROFILE=adminuser`

Created new function in AWS Lambda using hello-world-python template. Named `hello-world-python`. Handler `lambda_function.lambda_handler`. 
