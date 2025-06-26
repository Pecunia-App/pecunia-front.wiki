## Gestion des thèmes dynamiques (light/dark)

Le thème actif est appliqué via l’attribut `data-theme` sur la balise `<html>` :

```html
<html data-theme="light">
  ou
  <html data-theme="dark"></html>
</html>
```

Un système centralisé permet de faire correspondre un token logique à la bonne valeur du thème :

```scss
// styles/themes/tokens.scss
@use 'sass:map';
@use 'tokens.map' as tokens-map;

@function themed($key, $theme-name) {
  $entry: map.get(tokens-map.$tokens, $key);
  @if $entry == null {
    @return null;
  }
  $value: map.get($entry, $theme-name);
  @if $value == null {
    @return null;
  }
  @return $value;
}

@mixin themed-block($props-map) {
  @each $theme-name in $theme-names {
    :host-context([data-theme='#{$theme-name}']) & {
      @each $prop, $token in $props-map {
        #{$prop}: themed($token, $theme-name);
      }
    }
  }
}
```

**Explication simplifiée**

- `themed($key, $theme-name)` :  
  Cette fonction va chercher la bonne valeur d'une variable (token) selon le thème (clair ou sombre).  
  Exemple : si tu demandes la couleur de fond pour le thème "dark", elle te donne la bonne couleur.

- `themed-block($props-map)` :  
  Ce mixin applique plusieurs propriétés CSS selon le thème actif.  
  Tu lui donnes une liste de propriétés et il les applique automatiquement pour chaque thème.

- On utilise `:host-context([data-theme='#{$theme-name}'])` pour que le style change tout seul quand le thème change, sans toucher au code du composant.

- Ça évite de recopier la logique de thème partout (DRY) et chaque fonction/mixin a un but précis (S de SOLID).

---

### ✅ Exemple avec un bouton

```scss
@use '../../../styles/themes/tokens' as theme;
@use '../../../styles/tokens/variables-mobile' as *;

.btn-switch {
  //style classique
  padding: 10px;
  border-radius: 8px;
  cursor: pointer;

  // application des variables issues des tokens sur les 2 thèmes
  // mixin themed-block à utiliser
  @include theme.themed-block(
    (
      background-color: 'background-primary-default',
      color: 'text-neutral-default-inverse',
    )
  );

  &:hover {
    @include theme.themed-block(
      (
        background-color: 'background-primary-hover',
      )
    );

    // 🎯 Application uniquement pour le light
    // utiliser fonction themed avec :host-context([data-theme='light'])
    :host-context([data-theme='light']) & {
      color: theme.themed('text-neutral-default', 'light');
    }
  }
}
```

---

## 🎯 Pourquoi cette organisation ?

- **Chaque fichier ou fonction a un rôle précis** (S de SOLID)
- **Tout est centralisé** : on ne répète pas les valeurs (DRY)
- **Facile à faire évoluer** : ajouter un thème ou changer une couleur est simple
- **Lisible** : tout le monde comprend où et comment utiliser les outils du design system
