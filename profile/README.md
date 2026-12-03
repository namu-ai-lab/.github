<picture>
  <source media="(prefers-color-scheme: dark)" srcset="namu-github-fr-kola.png">
  <img alt="Namu. L’IA qui parle nos langues." src="namu-github-fr.png">
</picture>

<p align="center">
  <a href="https://www.namuai-lab.com/fr">namuai-lab.com</a> &nbsp;·&nbsp;
  <a href="https://developers.namuai-lab.com">Développeurs</a> &nbsp;·&nbsp;
  <a href="https://github.com/namu-ai-lab/community">Communauté</a> &nbsp;·&nbsp;
  <a href="https://github.com/namu-ai-lab/.github/blob/main/profile/README.en.md">English</a>
</p>

Namu AI Lab est l’unité de recherche de Namu. Nous construisons une IA de la parole qui entend, parle, traduit et converse dans les langues du Sahel.

**Hausa · Zarma · Peul · Kanouri · Tamasheq · Français**

### L’essayer

Parlez à Namu sur [namuai-lab.com](https://www.namuai-lab.com/fr). C’est une première version : elle peut se tromper. Quand elle se trompe sur un mot, [dites-le-nous](https://github.com/namu-ai-lab/community/issues/new?template=mistake.yml).

### Construire avec

```bash
pip install namu-ai      # ou : npm install namu-ai
```

```python
from namu import Namu

client = Namu()  # lit NAMU_API_KEY

audio = client.speech("Sannu da zuwa! Muna farin cikin jin muryarku.", voice="nadia")
open("bienvenue.wav", "wb").write(audio)
```

Les guides et la référence de l’API sont sur [developers.namuai-lab.com](https://developers.namuai-lab.com) (en anglais).

### Participer

| | |
| --- | --- |
| **Prêter votre voix** | Enregistrez votre langue sur [Ma voix compte](https://contribuer.namuai-lab.com) |
| **Signaler une erreur** | [Dites-nous](https://github.com/namu-ai-lab/community/issues/new?template=mistake.yml) ce que Namu a mal entendu, mal prononcé ou mal traduit |
| **Demander une langue** | [Demandez-nous](https://github.com/namu-ai-lab/community/issues/new?template=language.yml) une langue que nous ne couvrons pas encore |
| **Échanger avec nous** | Questions et idées dans les [Discussions](https://github.com/namu-ai-lab/community/discussions) |
| **Nous suivre** | [Communauté WhatsApp](https://chat.whatsapp.com/FT7S4XYFWTbB8yqZ5YzpWV) · [LinkedIn](https://www.linkedin.com/company/namuailab) · [X](https://x.com/namuai) · [Instagram](https://www.instagram.com/namuai.lab/) |

### Dépôts

| | |
| --- | --- |
| [community](https://github.com/namu-ai-lab/community) | Questions, idées et signalements de tous ceux qui utilisent Namu |
| [namu-sdks](https://github.com/namu-ai-lab/namu-sdks) | Les bibliothèques Python et JavaScript de l’API Namu |
| [developer-docs](https://github.com/namu-ai-lab/developer-docs) | La source de developers.namuai-lab.com |

<sub>« Namu » veut dire « à nous » en hausa.</sub>
