## Creating a new streamlit project

```bash
pr-st-cli new --help
```

### Options

#### PR-Streamlit-Template
You can use the Pernod Ricard streamlit template by passing the option like so:
```bash
pr-st-cli new --use-pr-st-template
```

#### Multipage
You can use the native multipage of streamlit by passing the option like so:
```bash
pr-st-cli new --multipage
```
This will create a `pages` folder where there will be an example page


#### Azure-keyvault
You can generate an python file named `vault.py` that will help you with your connections to azure keyvault by passing this option:
```bash
pr-st-cli new --azure-keyvault
```

#### Root of the project
You need to specify a path for the command. It will put the generated folders there.
```bash
pr-st-cli [OPTIONS] /path/to/my/project
```

By default the path is the current working directory