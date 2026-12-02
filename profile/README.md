<picture>
  <source media="(prefers-color-scheme: dark)" srcset="namu-github-en-kola.png">
  <img alt="Namu. AI that speaks our languages." src="namu-github-en.png">
</picture>

<p align="center">
  <a href="https://www.namuai-lab.com">namuai-lab.com</a> &nbsp;·&nbsp;
  <a href="https://developers.namuai-lab.com">Developers</a> &nbsp;·&nbsp;
  <a href="https://github.com/namu-ai-lab/community">Community</a> &nbsp;·&nbsp;
  <a href="https://github.com/namu-ai-lab/.github/blob/main/profile/README.fr.md">Français</a>
</p>

Namu AI Lab is the research unit of Namu. We build speech AI that can hear, speak, translate and converse in the languages of the Sahel.

**Hausa · Zarma · Fulfulde · Kanuri · Tamasheq · French**

### Try it

Talk to Namu on [namuai-lab.com](https://www.namuai-lab.com). It is an early preview, so it can be wrong. When it gets a word wrong, [tell us](https://github.com/namu-ai-lab/community/issues/new?template=mistake.yml).

### Build with it

```bash
pip install namu-ai      # or: npm install namu-ai
```

```python
from namu import Namu

client = Namu()  # reads NAMU_API_KEY

audio = client.speech("Sannu da zuwa! Muna farin cikin jin muryarku.", voice="nadia")
open("welcome.wav", "wb").write(audio)
```

Guides and the API reference are on [developers.namuai-lab.com](https://developers.namuai-lab.com).

### Take part

| | |
| --- | --- |
| **Lend your voice** | Record your language on [Ma voix compte](https://contribuer.namuai-lab.com) |
| **Report a mistake** | [Tell us](https://github.com/namu-ai-lab/community/issues/new?template=mistake.yml) what Namu misheard, mispronounced or translated wrong |
| **Ask for a language** | [Ask us](https://github.com/namu-ai-lab/community/issues/new?template=language.yml) for one we do not cover yet |
| **Talk with us** | Questions and ideas in [Discussions](https://github.com/namu-ai-lab/community/discussions) |
| **Follow** | [WhatsApp community](https://chat.whatsapp.com/FT7S4XYFWTbB8yqZ5YzpWV) · [LinkedIn](https://www.linkedin.com/company/namu-a) · [X](https://x.com/namuai) · [Instagram](https://www.instagram.com/namuai.inc) |

### Repositories

| | |
| --- | --- |
| [community](https://github.com/namu-ai-lab/community) | Questions, ideas and reports from everyone who uses Namu |
| [namu-sdks](https://github.com/namu-ai-lab/namu-sdks) | The Python and JavaScript libraries for the Namu API |
| [developer-docs](https://github.com/namu-ai-lab/developer-docs) | The source of developers.namuai-lab.com |

<sub>Namu means “ours” in Hausa.</sub>
