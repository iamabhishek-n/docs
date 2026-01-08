# Vectra Documentation

This directory contains the source code for the Vectra documentation, built with [Mintlify](https://mintlify.com/).

## Development

1. Install Mintlify CLI:
   ```bash
   npm i -g mint
   ```

2. Run the development server in this directory:
   ```bash
   mint dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Structure

- `docs.json`: Navigation and global configuration.
- `index.mdx`: Homepage.
- `concepts/`: Core concepts (Architecture, Providers, Retrieval, etc.).
- `guides/`: Usage guides (Configuration, Ingestion, Querying, etc.).
- `sdk/`: SDK-specific overviews (Node.js and Python).
- `images/`: Static assets.
