## Hi, I'm Sarvesh

I'm a junior at UCLA studying Computer Science and Engineering and Physics, graduating June 2028. I'm also the Founding AI Engineer at CorePillar, a VC-backed startup in stealth, where I work on evaluation and observability for AI agents.

Most of my code is Rust, Python and TypeScript. A lot of it ends up as low-level systems work: virtual display drivers, USB protocols, GPU video encoding and decoding, and peer-to-peer networking. I've won 25+ hackathon awards along the way.

[Portfolio](https://epiccodewizard.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/sarvesh-madullapalli/)

## What I'm working on

- **Tetherly** is an open-source Phone Link alternative for iPhone. A Swift app on the phone shares files, photos, clipboard, camera and mic over USB, Wi-Fi or Bluetooth, and a Rust app on the PC decodes the screen video on the GPU and shows the phone in Windows as a webcam, a mic and a drive. It's 230K+ lines of Rust and a 44K-line Swift app, with 2,300+ tests. [Website](https://tetherly.tools/) · [Code](https://github.com/EpicCodeWizard/tetherly) · [iPhone app code](https://github.com/EpicCodeWizard/tetherly-ios)
- **GradescopeCanvas** is an unofficial web app that shows Gradescope courses in a Canvas-style interface. Gradescope has no public API, so an async Rust server reads its pages with a custom HTML parser, and one Rust schema validates every call and generates the TypeScript client for the React frontend. [Website](https://gradescope-to-canvas.up.railway.app) · [Code](https://github.com/EpicCodeWizard/gradescope-to-canvas)
- **punchy** is a Python library that connects two programs directly, peer to peer, over an encrypted link. It starts 54 connection methods at once (hole punching, QUIC, WebRTC and more), moves to the fastest one that works, and switches paths without losing data if one drops. Install it with `pip install punchy`. [PyPI](https://pypi.org/project/punchy/) · [Code](https://github.com/EpicCodeWizard/punchy)
- **Desmos Music Player** turns a song into a Desmos graph you can hear. A Rust server finds the tune with signal processing alone, no trained models, and draws it as a line that Desmos plays with its Hear Graph button. [Website](https://whydoesmygraph.wtf) · [Code](https://github.com/EpicCodeWizard/desmos-music-player)
- **ScreenExtend** turns the browser on a phone or tablet into a wireless second monitor for Windows and macOS, with nothing to install on the phone or tablet. The host creates a virtual display, encodes it on the GPU and streams it over WebRTC. It's 150K+ lines of Rust with 1,800+ tests, and it has 5K+ downloads. [Website](https://screenextend.app/) · [Code](https://github.com/ScreenExtend/ScreenExtend)
- **Mathify** turns a math prompt into a narrated, animated video lesson. A set of agents writes Manim code and repairs it from render errors, which raised first-pass render success from 37% to 94%. Adobe recognized it at Los Altos Hacks VIII.

More projects are on [my portfolio](https://epiccodewizard.github.io/portfolio/#all-projects).

## Research

- Second author, [Monocular Badminton Speed Estimation with Air Drag and Court Geometry](https://arxiv.org/abs/2611.00031) (arXiv)
- Second author, "One-Step Gains, Rollout Losses: When Does Hard-Coding the Integrator Help?" (under review at L4DC 2027)
- Second author on a manuscript about small world models
- Third author, "Female Representation in Cardiothoracic Surgery Training: Eighteen-Year Trends in Independent and Integrated Pathways" (under review at JTCVS Open)
- Co-author on five other papers (manuscripts, under review or in preparation): memory in Mamba models, ensembles of AI-text detectors, real-time AI in cardiac surgery, early cardiothoracic surgery education, and patients using generative AI during clinical trials

## Coding time

<p align="center">
  <img alt="Hackatime coding stats" src="https://github-readme-stats.hackclub.dev/api/wakatime?username=12844&api_domain=hackatime.hackclub.com&custom_title=Hackatime+Stats&layout=compact&cache_seconds=0&langs_count=8&theme=nord" />
</p>
