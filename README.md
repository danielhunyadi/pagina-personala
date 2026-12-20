# Pagina personală – Daniel Hunyadi

Pagină web statică (un singur `index.html`, fără build) cu profilul academic și profesional: roluri, experiență, proiecte de cercetare, publicații (cu căutare și filtrare după indexare), cărți și contact.

## Actualizare

- Textele sunt direct în `index.html`.
- Lista de publicații este în blocul `<script id="data" type="application/json">` din `index.html` (câte un obiect `{c: categorie, t: text, u: link, y: an}`).
- Fotografia: `daniel-hunyadi.jpg`.
- Versiunea în engleză este în `en/index.html` (aceeași structură, texte traduse). Când modifici un text în română, actualizează-l și acolo.

## Publicare

La fiecare push pe `main`, workflow-ul `.github/workflows/pages.yml` publică site-ul pe GitHub Pages
(Settings → Pages → Source: **GitHub Actions**).
