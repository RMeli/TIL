# VScode

## Open Window from Integrated Terminal

Open a file in the current window from the integrated terminal:
```
code -r <FILE>
```
or
```
code --reuse-window <FILE>
```

## Copilot setup

Custom endpoints can be added to Copilot in the `chatLanguageModels.json` file.

??? example "CSCS setup"

    ```json
    [
        {
            "name": "CSCS",
            "vendor": "customendpoint",
            "apiKey": "${input:chat.lm.secret.-1be1a0f6}",
            "apiType": "chat-completions",
            "models": [
                {
                    "id": "zai-org/GLM-5.3",
                    "name": "GLM 5.3",
                    "url": "https://api.inference.cscs.ch/v1",
                    "toolCalling": true,
                    "vision": true,
                    "maxInputTokens": 976000,
                    "maxOutputTokens": 16384
                },
                {
                    "id": "moonshotai/Kimi-K2.7-Code",
                    "name": "Kimi 2.7 Code",
                    "url": "https://api.inference.cscs.ch/v1",
                    "toolCalling": true,
                    "vision": true,
                    "maxInputTokens": 262144,
                    "maxOutputTokens": 16384
                },
                {
                    "id": "zai-org/GLM-5.3-flash",
                    "name": "GLM 5.3 Flash",
                    "url": "https://api.inference.cscs.ch/v1",
                    "toolCalling": true,
                    "vision": true,
                    "maxInputTokens": 1032192,
                    "maxOutputTokens": 16384
                }
            ]
        }
    ]
    ```