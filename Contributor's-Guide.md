Guide for Contribution / Developer

# Folder Structure
```
.
├── apimap.py
├── CLI
|    ├── cli.py (parse configuration to generate cli)
│    └── handler.py (handles the argument parsed from cli)
├── Controller            
│    ├── Generator
|    |    └── swg.py (In Progress)
|    ├── Inventory
|    |    ├── psm210.py (extracts and counts endpoints and methods from postman collection v2.1.0)
|    |    └── swg301.py (extracts and counts endpoints and methods from openAPI specification v3.0.1)
|    └── Request        
|         └── request.py  (sends request based on template, checks response and output into JSON)
├── Output
│    └── Pages
|         ├── script (contain javascript scripts for HTML files)
|         ├── index.html (main html file)
|         ├── results.html (html file to display request.py output)
|         └── inventory.html(html file to display psm210.py and swg301.pt output)
├── Sample_Templates
|    ├── crAPI_Sample (contains yaml sample for crAPI challenges)
|    └── basicReq.yaml (basic yaml to demonstrate the different types of request)
|
├── LICENSE
└── README.md
```

# Guide on Expanding Functions
APIMAP is built with modularity and maintainability in mind. Therefore to add on functionality is as easy as 
   1. adding your own function file
   2. adding to `cli.py`
   3. adding to `handler.py` 

## 1. Adding your own `function.py`
- Just add a function file where you see fit.

## 2. Adding to `./CLI/cli.py`
- Add the command/subcommand to the python dictionary `commands={...}`

Below is a sample command with nested subcommand
```
commands = {...
            ...
'cmd': {
        'help': 'help to cmd',
        'subcommands': {
            'cmd_subcmd1': {
                'help': 'help for cmd_subcmd1',
                'args': {
                    'cmd_subcmd1_args': {
                        'help': 'args for cmd_subcmd1_args',
                        'type': str
                    }
                }
            },
            'cmd_subcmd2': {
                'help': 'help for cmd_subcmd2',
                'args': {
                    'cmd_subcmd2-args': {
                        'help': 'help for cmd_subcmd2_args',
                        'type': str
                    }
                }
            },
            'cmd_subcmd3': {
                'subcommands': {
                    'cmd_subcmd3_subcmd1':{
                        'help': 'help for cmd_subcmd3_subcmd1',
                        'args':{
                            'help': 'help for cmd_subcmd3_subcmd1'
                            'type': str
                         }
                    }
                }
            }
        }
    }
```

## 3. Adding to `./CLI/handler.py`
1. Import the `function.py`
2. Define a new handle function 

```
def handle_cmd_subcmd1(args):
   print(args.cmd_subcmd1_args)

def handle_cmd_subcmd3_subcmd1(args):
   print(args.cmd_subcmd3_subcmd1_args)
```

3. Add the function-command mapping to `command_handlers={}` found in `handle_commands()`.
```
command_handlers={
   {...
   ...
   },
   'cmd': {
            'cmd_subcmd1': handle_cmd_subcmd1,
            'cmd_subcmd2': handle_cmd_subcmd2,
            'cmd_subcmd3_subcmd1': handle_cmd_subcmd3_subcmd1
   }
}
```

