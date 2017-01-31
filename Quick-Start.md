Assuming you have Node.JS, Python installed here is a quick start to get all but the recommendation service running locally.

## Get the code

```
git clone https://github.com/IBM-Bluemix/logistics-wizard-controller.git
git clone https://github.com/IBM-Bluemix/logistics-wizard-erp.git
git clone https://github.com/IBM-Bluemix/logistics-wizard-webui.git
```

## On macOS, Linux

### Start the ERP service

Go the ```logistics-wizard-erp``` folder and run once to get all dependencies:
```
npm install
```

Then run:
```
npm start
```

The ERP service API available at http://0.0.0.0:3000/api/v1

It runs with an in-memory database. Refer to [these steps](https://github.com/IBM-Bluemix/logistics-wizard-erp/blob/master/README-BASIC.md#using-a-persistent-in-memory-database) to use a persistent store.

### Start the Controller service

Go the ```logistics-wizard-controller``` folder and run once to get all dependencies:
```
pip install virtualenv
virtualenv venv
source .env
pip install -r requirements.dev.txt
```

Then run:
```
python bin/start_web.py
```

The Controller API available at http://0.0.0.0:5000/api/v1

It talks to the ERP service API.

#### If you deploy the OpenWhisk actions for logistics-wizard-recommendation

Run:

```
OPENWHISK_AUTH=<your_auth_key> python bin/start_web.py
```

### Start the Web UI

Go the ```logistics-wizard-webui``` folder and run once to get all dependencies:
```
npm install
```

Then run:
```
CONTROLLER_SERVICE=http://0.0.0.0:5000 PORT=8080 npm start
```

The Web UI is available at http://0.0.0.0:8080

It talks to the Controller API.

## On Windows

### ERP

```
npm install
npm start
```

The ERP service API available at http://127.0.0.1:3000/api/v1

### Controller

```
pip install -r requirements.dev.txt
set PYTHONPATH=.
set ERP_SERVICE=http://localhost:3000
python bin\start_web.py
```

The Controller API available at http://127.0.0.1:5000/api/v1

### Web UI

```
npm install
set CONTROLLER_SERVICE=http://localhost:5000
set PORT=8080
npm run dev
```

The Web UI is available at http://127.0.0.1:8080
