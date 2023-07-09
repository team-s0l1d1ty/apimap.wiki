
░█████╗░██████╗░██╗███╗░░░███╗░█████╗░██████╗░
██╔══██╗██╔══██╗██║████╗░████║██╔══██╗██╔══██╗
███████║██████╔╝██║██╔████╔██║███████║██████╔╝
██╔══██║██╔═══╝░██║██║╚██╔╝██║██╔══██║██╔═══╝░
██║░░██║██║░░░░░██║██║░╚═╝░██║██║░░██║██║░░░░░
╚═╝░░╚═╝╚═╝░░░░░╚═╝╚═╝░░░░░╚═╝╚═╝░░╚═╝╚═╝░░░░░

# Roadmap
## Stage 1 [Envisioned Usage]
- [x] CLI 
   - [x] cli.py (able to parse dictionary to generate the CLI)
   - [x] handler.py (part 1 : able to parse dictionary to handle commands and subcommands)
   - [x] handler.py (part 2 : created dummy handlers, will include actual logic progressively when the relevant functions are ready)

- [ ] Generator
   - [x] Run through crAPI and come up with templates (/Sample_Templates/crAPI_Sample)
   - [ ] Run through c{api}tal and come up with templates
   - [ ] Ideating in Progress

- [ ] Authentication
   - [ ] Ideating in Progress

- [ ] Request 
   - [x] request.py (part 1: able to send requests based on yaml)
   - [x] request.py (part 2: able to check response status **code**, **header** and **text**)
   - [x] request.py (part 3: checks are passed out in json format and output in /Output folder)
   - [x] results.html (part 4: reports.json can be viewed with results.html in /Output/Pages folder)

- [ ] Inventory
   - [x] swg301.py (a file or directory of OpenAPI Specification v3.0.1 JSON or YAML files)
   - [x] psm210.py (a file or directory of Postman Collection v2.1.0 JSON files)
   - [x] inventory.html (inv.json can be viewed with inventory.html in /Output/Pages folder)

## Stage 2 [Expanded Capabilities]
- [ ] TBA

## Stage 3 [QoL Improvements]
- [ ] TBA