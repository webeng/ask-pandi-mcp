# Ask Pandi

Research a question and trace the answer back to its sources. Ask Pandi runs at `https://askpandi.com/api/mcp` and supports guest access without an API key.

## Gemini CLI

Run `gemini extensions install https://github.com/webeng/ask-pandi-mcp`. If your CLI rejects the Git clone configuration, run the following from a directory where you keep extensions:

```sh
git clone https://github.com/webeng/ask-pandi-mcp.git
gemini extensions install ./ask-pandi-mcp
```

In Gemini CLI, use `/mcp list` to check that Ask Pandi is connected.

## Cursor

[Add Ask Pandi to Cursor](https://cursor.com/en/install-mcp?name=ask-pandi&config=eyJ1cmwiOiJodHRwczovL2Fza3BhbmRpLmNvbS9hcGkvbWNwIn0%3D). Review the server URL before enabling the tools. The root plugin manifest also describes the connector for Agent Plugin clients.

## Try a question

> Use Ask Pandi to find the original source for the claim that a day on Venus is longer than its year. Give me the citation.

The assistant calls `ask_pandi` to prepare and submit the question, then uses `get_ask` to read the answer and its citations. A private receipt lets it resume the same request after a disconnect. Keep that receipt in the conversation.

[Connector guide](https://askpandi.com/connectors/ask-pandi) · [Privacy policy](https://askpandi.com/privacy-policy) · [Support](mailto:hello@askpandi.com)
