## 1. Create virtual env  
`python3 -m venv rasaenv `

## 2. Activate virtual env 
`source rasaenv/bin/activate `

## 3. Create project directory
`mkdir slackbot`
`cd slackbot`

## 4. Clone basic starter 
`git clone https://github.com/nutank/conversational-ai-using-rasa.git`

## 5. Install python dependencies
`pip install -r requirements.txt`

## 6. Install a spaCy English language model
`python -m spacy download en`  
 
## 7. Train NLU
`python -m rasa_nlu.train -c nlu_config.yml --data data/nlu.md -o models --fixed_model_name nlu --project current --verbose`

## 8. Tain RASA core
` python -m rasa_core.train -d domain.yml -s data/stories.md -o models/current/dialogue -c policies.yml `

## 9. To start action server
` python -m rasa_core_sdk.endpoint --actions actions `

## 10. Test RASA through  command line
` python -m rasa_core.run -d models/current/dialogue -u models/current/nlu --endpoints endpoints.yml `

## 11. Check RASA version   
`$python -c "import rasa_nlu; print(rasa_nlu.__version__);"`

`$python -c "import rasa_core; print(rasa_core.__version__);"`


## 12. Checkout to latest code 
git fetch -p
git checkout nlu-training-core

`$python -c "import rasa_core; print(rasa_core.__version__);"`

https://api.slack.com/apps?new_app=1

## NgRok
https://dashboard.ngrok.com/get-started

## NgRok auth code
https://dashboard.ngrok.com/auth

## Run NgRok

`./ngrok authtoken <authcode>`

## Command to generate ngrok url 
> ngrok http 5004

## Link to be pasted in slack events

https://<your_ngrok_url>/webhooks/slack/webhook 