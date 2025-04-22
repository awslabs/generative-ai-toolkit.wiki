Bugs and feature requests should be GitHub issues. The page here is meant as an informal notepad for maintainers of the Generative AI Toolkit.

1. The Web UI doesn't look nice in dark mode
2. Create an entry-point in pyproject.toml so you can spin up the Web UI for a conversation ID
3. Create an entry-point in pyproject.toml so you can spin up the AWS X-Ray console for a conversation ID
4. Support multi modal user input, e.g. images
5. Should tracing be subject to a sampling % on client side? E.g. only trace 5% of all incoming requests? To be based off of conversation ID, so a Conversation ID is integrally traced or not. Potentially only add this, to the `OtlpTracer`.
