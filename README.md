# Counterflow

Compare how the age mix changed when the combined dependency ratio barely moved.

[Open Counterflow](https://winterlabs.srv1165436.hstgr.cloud/counterflow/) · [Watch the 78-second film](https://winterlabs.srv1165436.hstgr.cloud/counterflow/watch.html) · [Read the project notes](projects/counterflow/README.md)

[![Counterflow film poster](projects/counterflow/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/counterflow/watch.html)

Built for [2027 IASC Data Analysis Competition](https://iasc-isi.org/2026/11/03/call-for-entries-to-the-2027-iasc-data-analysis-competition/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/counterflow/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/counterflow/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py counterflow
```

To test the hosted app and film playback, run `python test/flows.py counterflow --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/counterflow/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/6d59c5ad22a8490eae3e2682dff18a3dbb163e30/projects/counterflow/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/6d59c5ad22a8490eae3e2682dff18a3dbb163e30/motion/counterflow) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/counterflow.mp4) or read the [captions](projects/counterflow/captions.vtt). The film’s SHA-256 digest is `fd44e23eda33e110e41fc5d0c839c2b36cc5e944807c0d5199fff1fe92b4d6c9`.
