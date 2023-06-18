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

## Guide on Extending 
