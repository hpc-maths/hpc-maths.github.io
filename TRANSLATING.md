# English version of the site

The French site is the main site. The `i18n_subsites` plugin builds a second
copy of it in `public/en/`, served at `/en/`. A button in the top bar of every
page links to the same page in the other language.

Three kinds of text are translated in three different places.

## 1. Texts of the theme templates

The fixed texts of `themes/hpc_math_theme/templates/` (menu, footer, page
headings, labels such as « Lieu : ») are wrapped in `{{ _('...') }}` or
`{% trans trimmed %}...{% endtrans %}`. The French text is the message
identifier; its English translation is in the gettext catalogue
`themes/hpc_math_theme/translations/en/LC_MESSAGES/messages.po`.

After adding or changing such a text in a template, update the catalogue
(Babel is needed only for this step, not for building the site):

```bash
pip install Babel
cd themes/hpc_math_theme
pybabel extract --mapping-file=babel.cfg --output-file=translations/messages.pot \
    --project=HPC@Maths --add-location=file --sort-by-file --no-wrap .
pybabel update --input-file=translations/messages.pot --output-dir=translations \
    --locale=en --no-wrap
# translate the new or fuzzy entries in translations/en/LC_MESSAGES/messages.po, then
pybabel compile --directory=translations --statistics
```

Commit `messages.pot`, `messages.po` and the compiled `messages.mo`: the
GitHub Pages workflow uses the compiled file as it is.

The menu entries are not in the catalogue: they are set by `MENUITEMS`, and
the English ones by `I18N_SUBSITES["en"]["MENUITEMS"]` in `pelicanconf.py`.

## 2. Repeated metadata values

Event venues (`place`), generic event descriptions (`shortdescription`) and
member positions (`fonction`) repeat across many content files. Their English
versions are in `I18N_SUBSITES["en"]["CONTENT_METADATA_TRANSLATIONS"]` in
`pelicanconf.py`, keyed by the French value as written in the content file.
A value missing from that dictionary is displayed unchanged in the English
site, so a new venue appears in French until it is added there.

Talk titles and abstracts are not translated: they stay in the language in
which the speaker wrote them.

## 3. Content pages

A page without a `lang` field appears unchanged in both sites. To give a page
an English version:

1. add `lang: fr` to the French file;
2. create the English file next to it, with `lang: en` and a `slug` equal to
   the slug of the French page (its file name without extension, since
   `SLUGIFY_SOURCE = "basename"`), for instance for `recherche.md`:

   ```
   title: Recherche
   date: 2023-01-01
   lang: en
   slug: recherche
   ```

   Keep the `title` of the French file when the theme selects the page
   template by title (`page.html` does so for `codes`, `events`, `members`,
   `enseignements` and `partenaires`).

The French site then shows the French file, and `/en/` shows the English one.
Without step 1 the build fails with "There are 2 original (not translated)
items with slug ...".
