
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
   - [ ] handler.py (part 2 : created dummy handlers, will include actual logic progressively when the relevant functions are ready)
- [ ] Generator
   - [x] swg.py (part 1 : parse swagger doc in json or yaml)
   - [ ] swg.py (part 2 : extract endpoints and methods to be passed to inv.py)
   - [ ] inv.py (standard methods to inventory swagger or postman)
   - [ ] test.py (standard methods to generate the various test cases)
   - [ ] auth.py (methods to generate authentication yaml for various cases)

- [ ] Authentication
   - [ ] auth.py (sends authentication requests)
- [ ] Request 
   - [ ] request.py (currently able to send response based on yaml, but have not done anything on response handling)
   - [ ] response.py (? handle response ?)
   - [ ] auth.py (part 1 : send authentication requests)
   - [ ] auth.py (part 2 : extract token or cookie based on option chosen)

## Stage 2 [Expanded Capabilities]
- [ ] Generator
   - [ ] psm.py (similar to swg.py but for postman collection)
- [ ] Authentication
   - [ ] more authentication methods supported(TBA)

## Stage 3 [QoL Improvements]
- [ ] TBA