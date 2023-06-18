# Installation
Install Dependencies
```
pip install pyyaml requests argparse
```

# Envisioned Usage
## To Execute Test
Step 1 : generate YAML template 

``` 
python apimap.py gen swg bola {/path/to/openapi specs}
```

Step 2 : generate authentication token

```
python apimap.py gen auth jwt 
```

Step 3 : generate jwt token based on auth yaml

```
python apimap.py req auth {path/to/auth.yaml} {dest/path/auth_token}
```

Step 4 : Executing the test 

```
python apimap.py req {path to req testing template} {path to auth_token} {output folder}
```

## To get an Inventory based on openAPI specs or postman collection
```
# for swagger doc
python apimap.py gen swg inv {path to specs}
``` 

# Template Writing
Template conforms to all the parameters used in `Requests` library. Shown below are simple `GET` requests.

## Sending GET requests
```
requests:
  - url: https://github.com
    method: GET

  - url: https://google.com
    method: GET
```

## Sending Proxied requests
```
Work in Progress
```