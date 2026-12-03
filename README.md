<p align="center">
  <img width="100%" alt="Abhishek Bidare — Can it run offline? Field notes on edge AI and machine learning."
    src="https://capsule-render.vercel.app/api?type=rect&amp;height=215&amp;color=0:101B20,70:153D40,100:21645B&amp;text=Can%20it%20run%20offline%3F&amp;fontColor=ECF8EB&amp;fontSize=56&amp;fontAlign=50&amp;fontAlignY=46&amp;desc=ABHISHEK%20BIDARE%20%20%2F%20%20EDGE%20AI%20FIELD%20NOTES&amp;descSize=15&amp;descAlign=50&amp;descAlignY=68" />
</p>

<p align="center">
  <a href="https://abhishek-black.vercel.app/"><b>Portfolio ↗</b></a>
  &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/abhishekbidare/">LinkedIn</a>
  &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="mailto:abhishekbidare2003@gmail.com">Email me</a>
</p>

I'm **Abhishek**, a final-year Computer Science student. I build AI for the hardware I have on my desk. That means fitting a voice assistant into 4 GB of VRAM, running a language model on a Raspberry Pi, and figuring out when its answer is reliable enough to use.

## On the workbench

### Arthur &nbsp;·&nbsp; An offline desktop assistant

> **The design brief** &nbsp; Unplug the network. Open a document. Ask a question out loud. Get a spoken answer with a page you can check.

Arthur brings document search, speech recognition, and local language inference into one Windows app. I used KV-cache quantization to fit longer conversations into the GPU’s memory budget.

`4 GB VRAM` &nbsp; `Tauri + React` &nbsp; `Ollama` &nbsp; `whisper.cpp` &nbsp; `Piper`

## From my field notebook

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>RESEARCH &nbsp; / &nbsp; IEEE IRAI 2026</sub>
      <h3>When should a model hold back?</h3>
      <p>For my first-author paper, I ran INT4 Phi-3 Mini on a Raspberry Pi 4 for industrial fault diagnosis. An entropy gate flags uncertain repair guidance before it reaches the operator.</p>
      <code>llama.cpp</code> <code>Raspberry Pi 4</code>
    </td>
    <td width="50%" valign="top">
      <sub>MACHINE LEARNING &nbsp; / &nbsp; LANGGRAPH</sub>
      <h3>What drove the prediction?</h3>
      <p>My Autonomous Data Scientist takes a dataset through feature engineering and model selection. It uses SHAP to show which inputs the model relied on and flag possible leakage for review.</p>
      <code>XGBoost</code> <code>SHAP</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>FINTECH &nbsp; / &nbsp; AMEX CODE STREET 2026</sub>
      <h3>Which cases need a second look?</h3>
      <p>I built Docket to triage financial disputes. It uses the uncertainty in a decision to route a case toward automatic resolution or human review.</p>
      <code>FastAPI</code> <code>ChromaDB</code>
    </td>
    <td width="50%" valign="top">
      <sub>ROBOTICS &nbsp; / &nbsp; NIDAR AIRMOUSE</sub>
      <h3>Where am I without GPS?</h3>
      <p>I'm working on indoor drone navigation with a Jetson Orin Nano. The drone uses onboard vision to map its surroundings and estimate its position as it moves.</p>
      <code>Visual SLAM</code> <code>Nav2</code>
    </td>
  </tr>
</table>

**Competition highlight** &nbsp; Team SwayamDrishti placed in the **Top 30 at ISRO IRoC-U** with our GPS-denied autonomous UAV.

---

<p align="center">
  <sub>ABHISHEK BIDARE &nbsp; / &nbsp; <a href="https://abhishek-black.vercel.app/">EXPLORE MY PORTFOLIO ↗</a></sub>
</p>
