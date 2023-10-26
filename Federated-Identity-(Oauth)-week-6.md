1. Go to GitHub -> Settings -> Developer Settings -> OAuth Apps

2. 
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/6fd71305-073c-4a65-bfa4-9278f8c1d075)

3. Create a python flask application on x=ubuntu-wan to test the oauth github application, first install python
- `apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev`
- `apt install python3.10-venv`
- `pip3 install virtualenvwrapper`

4. Customize the Flask app
- `Mkdir oauthlab` and `cd` to that directory
- Create a `creds.json` file
`{`
    `"client_id":"potato",`
    `"client_secret":"carrot",`
    `"authorization_base_url":"https://github.com/login/oauth/authorize",`
    `"token_url":"https://github.com/login/oauth/access_token"`
`}`
- Replace potato with the client id from the oauth Test app
- Replace carrot with the client secret generated from the oauth Test app

