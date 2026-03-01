# Projet final – Site web complet

Mettre en pratique un workflow Git complet sur un mini site web.

## Structure fournie

```
tp16-projet-final/
├── css/          ← vos styles ici
├── js/           ← vos scripts ici
├── pages/        ← pages HTML ici (about, contact, blog)
├── index.html    ← à créer
└── README.md
```

## Workflow à suivre

```
main:    ●──────────────────────────────────────●  (v1.0.0)
          \                                    /
develop:   ●──●──────────────────────────────●
               \──feature/homepage ──/
                 \──feature/about ──/
                   \──feature/contact ──/ (avec conflit !)
                     \──feature/blog ──/
                       \──feature/footer ──/
                         \──release/1.0.0 ──/
```

## Tâches

1. **Setup** : créer `develop` depuis `main`
2. **Homepage** : branche `feature/homepage` → `index.html` + `css/style.css` → merge dans `develop`
3. **About** : branche `feature/about` → `pages/about.html` → merge dans `develop`
4. **Contact** : branche `feature/contact` → `pages/contact.html`. Modifier la nav sur `develop` pour **provoquer un conflit** lors du merge. Résoudre et merger.
5. **Blog** : branche `feature/blog` → `pages/blog.html` (2 articles) → merge dans `develop`
6. **Footer** : branche `feature/footer` → footer dans les pages → merge dans `develop`
7. **Release** : `release/1.0.0` → `CHANGELOG.md` → merge dans `main` → tag `v1.0.0`
8. **Bonus** : `feature/responsive` → CSS media queries → `release/v1.1.0`

## Contraintes

- Commits en **Conventional Commits** (`feat:`, `fix:`, `style:`, `docs:`)
- Au moins **1 conflit** résolu manuellement
- Au moins **2 tags** (`v1.0.0` et `v1.1.0`)
