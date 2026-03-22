# Kakudokan Oslo – Nettside

Statisk nettside for Kakudokan Oslo, Tenshin Shoden Katori Shinto Ryu.

## Mappestruktur

```
kakudokan-oslo/
├── index.html          ← Hovedsiden
├── admin/
│   ├── index.html      ← Innloggingsside for redaktører
│   └── config.yml      ← CMS-konfigurasjon
├── images/
│   ├── segl.png        ← Klubbens segl
│   ├── scroll.png      ← Bakgrunnsbilde hero
│   └── nyheter/        ← Bilder lastet opp via CMS
├── netlify.toml        ← Netlify-konfigurasjon
└── _redirects          ← URL-regler
```

## Publisere på Netlify (anbefalt)

### Første gangs oppsett (~30 minutter)

1. **Opprett konto på [netlify.com](https://netlify.com)** (gratis)
2. **Dra og slipp hele denne mappen** til Netlify-dashbordet
   → Siden er live på en `.netlify.app`-adresse umiddelbart
3. **Koble til GitHub** (valgfritt, men anbefalt for CMS):
   - Opprett gratis konto på [github.com](https://github.com)
   - Last opp mappen som et nytt repository
   - I Netlify: Site settings → Build & deploy → Link to Git
4. **Aktiver Netlify Identity** (for CMS-innlogging):
   - I Netlify: Site settings → Identity → Enable Identity
   - Scroll ned → Registration → Invite only
   - Invite users → legg til e-postadressene som skal ha tilgang
5. **Aktiver Git Gateway**:
   - Site settings → Identity → Services → Enable Git Gateway

### Legge til nyheter (etter oppsett)

1. Gå til `https://ditt-domene.no/admin`
2. Logg inn med e-post og passord
3. Klikk «Nyheter» → «Ny nyhet»
4. Fyll inn tittel, dato, kategori, ingress og innhold
5. Klikk «Publiser» → nyheten er live!

### Eget domene

1. Kjøp domene hos [Domeneshop.no](https://domeneshop.no) (~150 kr/år)
2. I Netlify: Domain settings → Add custom domain
3. Følg instruksjonene for DNS-oppsett (Domeneshop hjelper med dette)

## Oppdatere innhold direkte i koden

For større endringer (tekst, design, nye seksjoner):
- Rediger `index.html` i en teksteditor (f.eks. gratis [VS Code](https://code.visualstudio.com))
- Last opp endret fil til GitHub → Netlify publiserer automatisk

## Kontakt / teknisk hjelp

Nettsiden er laget med ren HTML og CSS – ingen rammeverk eller byggeprosess.
All kode kan leses og redigeres direkte.
