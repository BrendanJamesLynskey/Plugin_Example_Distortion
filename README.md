# Distortion &amp; Saturation

An interactive, single-page presentation on memoryless waveshaping distortion — the nonlinear curve at the heart of every overdrive, fuzz, saturator and amp-simulator. It builds the theory from first principles (the transfer function $y=f(x)$, harmonic generation via Chebyshev polynomials, symmetric vs asymmetric shapers), explains the aliasing problem that plagues naive digital distortion and its cure by oversampling, and backs it all with a fully working, hand-written multi-algorithm saturator running in an `AudioWorklet` so the maths on screen is the code making the sound.

**▶ Live site:** https://brendanjameslynskey.github.io/Plugin_Example_Distortion/

Part of the [DSP & Music](https://github.com/BrendanJamesLynskey/DSP_and_Music) collection.

## Contents
- **Overview** — linear vs nonlinear systems, and why distortion means "new frequencies".
- **Memoryless waveshaping** — the transfer function $y=f(g\cdot x)$, symmetry and curvature, the Taylor picture.
- **Harmonics** — Chebyshev polynomials $T_n(\cos\theta)=\cos n\theta$, why a monomial $x^k$ makes harmonics up to the $k$-th, odd vs even harmonics, and intermodulation on chords.
- **A gallery of shapers** — hard clip, soft cubic $x-\tfrac{x^3}{3}$, $\tanh$, arctan and an asymmetric diode curve, with an interactive transfer-curve explorer.
- **Aliasing &amp; oversampling** — how harmonics above Nyquist fold back, the upsample → low-pass → shape → low-pass → downsample recipe, an antiderivative anti-aliasing (ADAA) aside, and the deliberate aliasing of a bit-crusher.
- **The live saturator** — a plugin-styled demo with drive, bias, tone, output, mix and bit-depth knobs, shaper and oversampling selectors, three sources (built-in saw-chord loop, microphone, dropped/chosen file), A/B bypass, and live spectrum, waveform and transfer-curve visualisations.
- **In JUCE / C++** — the same effect with `juce::dsp::WaveShaper`, `juce::dsp::Oversampling<float>`, a `ProcessorChain`-style layout and APVTS parameters.
- **History** — valve overdrive, the Maestro FZ-1, diode/transistor clippers, tape and transformer colour, digital amp sims and modern anti-aliasing.
- **References** — Zölzer's DAFX, Julius Smith, Le Brun's waveshaping synthesis, Parker/Zavalishin/Bilbao on ADAA, and Yeh/Abel/Smith on tube modelling.

## Credits
Built by Brendan Lynskey. Maths rendered with KaTeX. Audio via the Web Audio API.
