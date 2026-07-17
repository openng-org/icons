# OpenNG Icons

[PrimeNG is no longer open source](https://www.openng.org/blog/primeng-is-no-longer-open-source). As of June 2026, PrimeTek archived the official PrimeNG GitHub repository — along with PrimeIcons — and moved future major versions (starting with v22) to a commercial licensing model.

To ensure continued open-source support for those who rely on it, OpenNG has created `@openng/icons`, a community fork based on the final MIT-licensed version of PrimeIcons. It is the icon library for [Optimus UI](https://github.com/openng-org/optimus-ui), our community fork of PrimeNG.

We are currently working on the first release! You can follow our progress and join the discussion on our [roadmap](https://github.com/openng-org/optimus-ui/discussions/1289).

## Drop-in compatible

All icons keep their existing `pi pi-*` class names, so switching from PrimeIcons requires no changes to your templates or styles — only the package name and the stylesheet import change.

```html
<i class="pi pi-check"></i>
<i class="pi pi-times"></i>
```

Update your stylesheet import to the new package:

```css
@import "@openng/icons/openng-icons.css";
```

## License

Licensed under the MIT License — see [LICENSE](./LICENSE). Based on the final MIT-licensed release of PrimeIcons by PrimeTek.
