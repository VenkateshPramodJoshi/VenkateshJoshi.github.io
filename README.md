# My academic website

| To change | Edit |
|---|---|
| Name, email, university, icons | `_config.yml` |
| About, experience, projects, education, **links** | `index.md` |
| Papers and theses | `_data/publications.yml` |
| Photo | replace `assets/img/photo.jpg` |
| CV | upload `assets/files/cv.pdf`, then switch on `cv_link` in `_config.yml` |

To add a link in `index.md`: `- [Name of link](https://address.com): short description`

No papers yet? Delete the `{% include_relative _includes/publications.md %}` line in `index.md`.

If the site stops updating, look at the Actions tab. The usual cause is a missing quotation mark in `_config.yml` or `publications.yml`.

Based on [minimal-light](https://github.com/yaoyao-liu/minimal-light) by Yaoyao Liu (CC0-1.0).
