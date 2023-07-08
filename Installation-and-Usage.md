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
Template conforms to all the parameters used in `requests.request()`. Shown below are sample `GET` requests.
On top of that we have also handled `allow_redirects`, `proxies` and `verify`.

Check out [Sample Templates](https://github.com/team-s0l1d1ty/apimap/tree/main/Sample_Templates) for more examples!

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
requests:
  - url: https://github.com
    method: GET
    verify: false
    proxies:
      http: http://proxy_url_or_ip:8080
      https: http://proxy_url_or_ip:8080

  - url: https://google.com
    method: GET
    verify: false
    proxies:
      http: http://proxy_url_or_ip:8080
      https: http://proxy_url_or_ip:8080
```

Shown below are sample `GET` requests with response checks. Currently, we are able to check for `status_code`, `headers` and `text`. 

## Sending GET requests with response checks
```
requests:
  - url: https://github.com
    method: GET
    response_checks:
      - status_code: 200
      - headers:
          - name: Content-Type
            value: text/html
      - text:
          - pattern: random strings
          - pattern: GitHub

  - url: https://google.com
    method: GET
    response_checks:
      - status_code: 200
      - headers:
          - name: Content-Type
            value: text/html
      - text:
          - pattern: Google
          - pattern: Search
```

## Sending GET POST PUT DELETE PATCH
Check out [basicReq.yaml](https://github.com/team-s0l1d1ty/apimap/blob/main/Sample_Templates/basicReq.yaml)

# JSON Template Work Around
There is currently no plans to use JSON templates, but there might be in the future.

In the event that the environment that APIMAP is running in requires as little dependencies as possible and `PyYaml` cannot be installed, a JSON workaround has been included. The functions responsible are as follows. We have already added the relevant code. All that is needed to be done is to remove `yaml` from the import, un-comment the JSON related code and comment the YAML related code (see below). 

```
def send_requests(path):
    if os.path.isfile(path):
        return send_request(path)
    elif os.path.isdir(path):
        responses = []
        for filename in os.listdir(path):
            # if filename.endswith('.json')
            if filename.endswith('.yaml') or filename.endswith('.yml'):
                template_path = os.path.join(path, filename)
                response = send_request(template_path)
                responses.extend(response)
        return responses

def send_request(template_path):
    with open(template_path) as template_file:
        template = yaml.safe_load(template_file)
        # template = json.load(template_file)
```

  