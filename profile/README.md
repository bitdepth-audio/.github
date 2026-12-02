<p align="center">
  <a href="https://bitdepth.audio"><img src="img/bloom.png" alt="Bloom by Bitdepth: I'm building a DAW. Alone." width="760"></a>
</p>

<h3 align="center">Bloom: a DAW for Apple Silicon Macs, and the instruments inside it.</h3>

<p align="center">
  <a href="https://bitdepth.audio">Website</a> ·
  <a href="https://ryanbahan.gumroad.com/l/bloom">Early access</a> ·
  <a href="https://discord.com/invite/Pzs5bxfKk">Discord</a> ·
  <a href="https://www.reddit.com/r/bitdepth_audio/">r/bitdepth_audio</a> ·
  <a href="https://www.youtube.com/@bitdepth_audio">YouTube</a>
</p>

---

**Bitdepth Audio** is one musician-engineer building a DAW from the audio engine up.

- **Built for the Mac you own.** ARM-native, multicore by design, GPU where it helps.
- **AI where you want it.** An assistant for channel setup, gain staging and tuning. Never a song generator.
- **Instruments hardware can't build.** A reverb that remembers, an effect that learns your playing, tape you can draw on.
- **Plays well with others.** Hosts VST3 and CLAP plugins and Neural Amp Modeler (`.nam`) files, and ships an MCP server so Claude can arrange, mix and render.

<p align="center"><img src="img/plugins.png" alt="The Bitdepth plugins: amps, reverbs, delays, synths, EQs and dynamics" width="900"></p>

## Repositories

| Repo | What it is |
|---|---|
| [**stave-plugins**](https://github.com/bitdepth-audio/stave-plugins) | The Bitdepth plugins: amps, a cabinet, reverbs, delays, resonators and synths. CLAP + VST3, macOS. They work in Bloom and in any other DAW. |
| [**stave**](https://github.com/bitdepth-audio/stave) | Stave, the from-scratch Rust audio plugin framework underneath them: hand-written CLAP + VST3 bindings, an in-process debugger, and a standalone host with DSP analysis tools. |
| [**bitdepth.audio**](https://github.com/bitdepth-audio/bitdepth.audio) | The website, [bitdepth.audio](https://bitdepth.audio). |

## Get involved

- **Try Bloom:** [early access](https://ryanbahan.gumroad.com/l/bloom) for macOS 11+ on Apple Silicon.
- **Tell me what breaks:** [Discord](https://discord.com/invite/Pzs5bxfKk) or [r/bitdepth_audio](https://www.reddit.com/r/bitdepth_audio/).
- **Plugin developers:** Stave is for you. Open an issue or a discussion on [stave](https://github.com/bitdepth-audio/stave).
