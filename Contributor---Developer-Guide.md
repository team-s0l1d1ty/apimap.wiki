# Contributor / Developer Guide
Guide for Contribution / Developer

## Folder Structure
```
.
├── apimap.py
├── CLI
|    ├── cli.py (parse configuration to generate cli)
│    └── handler.py (handles the argument parsed from cli)
├── Controller            
│    ├── Generator
|    |    ├── swg.py (stage 1)
|    |    ├── psm.py (stage 2)
|    |    ├── inv.py (stage 2)
|    |    └── Authentication
|    |    |    └── basic_login.py (stage 1)     
|    └── Request        
|         ├── request.py  (stage 1)
|         ├── response.py (stage 1)    
|         └── Authentication
|              └── auth.py (stage 1)   
├── Templates
|    └── skeleton_template.yaml
├── LICENSE
└── README.md
```

## Guide on Expanding Functions
APIMAP is built with modularity and maintainability in mind. Therefore to add on functionality is as easy as 
   1. adding your own function file
   2. adding to `cli.py`
   3. adding to `handler.py` 

### Adding your own `function.py`
- Just add a function file where you see fit.

### Adding to `./CLI/cli.py`
- Add the command/subcommand to the python dictionary `commands={...}`

Below is a sample command with nested subcommand
```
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

### Adding to `./CLI/handler.py`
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

