Most of the rational for the following color system can be found in issue [#309](https://github.com/bastislack/highline-freestyle/issues/309).

# Color theme

For the app we use the color theme colors for both our own components and the shadcn components which use the theme colors automatically. The theme can mainly be described as "Primay and Grey". All theme colors are shown and explained in the following section. For colors that are only needed sporadically, the standard TailwindCSS colors are used (see last section).

There currently is and for the foreseeable future there will only be a light theme.

## All colors

To use the colors they are written in the form `row-column`, like for example `secondary-300`, `primary` or `destructive-foreground`. Then use them like regular TailwindCSS colors. To set the background to the primary color for example use `bg-primary`. See the descriptions in the following section for explanations on when to use which color.

|  | 50 | 100 | 200 | 300 | 400 | 500 |--- | 600 | 700 | 800 | 900 | 950 | foreground |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Main** |
| primary | ![#eff3fc](https://placehold.co/50x32/eff3fc/eff3fc.png) | ![#d0defb](https://placehold.co/50x32/d0defb/d0defb.png) | | ![#8aacf4](https://placehold.co/50x32/8aacf4/8aacf4.png) | | | ![#2563eb](https://placehold.co/50x32/2563eb/2563eb.png) | | ![#1147bb](https://placehold.co/50x32/1147bb/1147bb.png) | | ![#0d358c](https://placehold.co/50x32/0d358c/0d358c.png) | ![#09235d](https://placehold.co/50x32/09235d/09235d.png) | ![#f8fafc](https://placehold.co/50x32/f8fafc/f8fafc.png) |
| secondary | ![#f9fafb](https://placehold.co/50x32/f9fafb/f9fafb.png) | ![#f3f4f6](https://placehold.co/50x32/f3f4f6/f3f4f6.png) | ![#e5e7eb](https://placehold.co/50x32/e5e7eb/e5e7eb.png) | ![#d1d5db](https://placehold.co/50x32/d1d5db/d1d5db.png) | ![#9ca3af](https://placehold.co/50x32/9ca3af/9ca3af.png) | ![#6b7280](https://placehold.co/50x32/6b7280/6b7280.png) | ![#f3f4f6](https://placehold.co/50x32/f3f4f6/f3f4f6.png) | ![#4b5563](https://placehold.co/50x32/4b5563/4b5563.png) | ![#374151](https://placehold.co/50x32/374151/374151.png) | ![#1f2937](https://placehold.co/50x32/1f2937/1f2937.png) | ![#111827](https://placehold.co/50x32/111827/111827.png) | ![#030712](https://placehold.co/50x32/030712/030712.png) | ![#111827](https://placehold.co/50x32/111827/111827.png) |
| muted | | | | | | | ![#f1f5f9](https://placehold.co/50x32/f1f5f9/f1f5f9.png) | | | | | | ![#64748b](https://placehold.co/50x32/64748b/64748b.png) |
| accent | | | | | | | ![#f1f5f9](https://placehold.co/50x32/f1f5f9/f1f5f9.png) | | | | | | ![#0f172a](https://placehold.co/50x32/0f172a/0f172a.png) |
| destructive | ![#fcefef](https://placehold.co/50x32/fcefef/fcefef.png) | ![#fde8e8](https://placehold.co/50x32/fde8e8/fde8e8.png) | | ![#f7a1a1](https://placehold.co/50x32/f7a1a1/f7a1a1.png) | | | ![#ef4444](https://placehold.co/50x32/ef4444/ef4444.png) | | ![#bc1010](https://placehold.co/50x32/bc1010/bc1010.png) | | ![#8d0c0c](https://placehold.co/50x32/8d0c0c/8d0c0c.png) | ![#5e0808](https://placehold.co/50x32/5e0808/5e0808.png) | ![#f8fafc](https://placehold.co/42x28/f8fafc/f8fafc.png) |
| | | | | | | | | | | | |
| **Skill** | | | | | | | | | | | |
| skill1 | | | | | | | ![#ff5544](https://placehold.co/50x32/ff5544/ff5544.png) | | | | | | |
| skill2 | | | | | | | ![#ff8b43](https://placehold.co/50x32/ff8b43/ff8b43.png) | | | | | | |
| skill3 | | | | | | | ![#ffbf43](https://placehold.co/50x32/ffbf43/ffbf43.png) | | | | | | |
| skill4 | | | | | | | ![#fff265](https://placehold.co/50x32/fff265/fff265.png) | | | | | | |
| skill5 | | | | | | | ![#c8f17c](https://placehold.co/50x32/c8f17c/c8f17c.png) | | | | | | |
| skill6 | | | | | | | ![#8be9b8](https://placehold.co/50x32/8be9b8/8be9b8.png) | | | | | | |
| skill7 | | | | | | | ![#59deff](https://placehold.co/50x32/59deff/59deff.png) | | | | | | |
| | | | | | | | | | | | |
| **Other** | | | | | | | | | | |
| background | | | | | | | ![#ffffff](https://placehold.co/50x32/ffffff/ffffff.png) | | | | | | |
| foreground | | | | | | | ![#020817](https://placehold.co/50x32/020817/020817.png) | | | | | | |
| border | | | | | | | ![#e2e8f0](https://placehold.co/50x32/e2e8f0/e2e8f0.png) | | | | | | |
| input | | | | | | | ![#e2e8f0](https://placehold.co/50x32/e2e8f0/e2e8f0.png) | | | | | | |
| card | | | | | | | ![#ffffff](https://placehold.co/50x32/ffffff/ffffff.png) | | | | | | ![#020817](https://placehold.co/50x32/020817/020817.png) |
| popover | | | | | | | ![#ffffff](https://placehold.co/50x32/ffffff/ffffff.png) | | | | | | ![#020817](https://placehold.co/50x32/020817/020817.png) |

## Which color for which purpose?

- **Primary:** Used in the traditional sense. Whenever color is needed, the primary color is used. It marks clickable or important objects. The primary color comes in multiple different shades.
- **Secondary:** The default color is used for filled elements that shouldn't be of the primary color. Buttons of less importance, badges, icons if needed, separator lines, a darker (not dark) color etc. ~It is supposed to be used as a background color only, not a text color.~ Use secondary-foreground for text. **More generally the secondary color and all its shades should be used if a gray color is needed.** If a muted color is needed for text refer to the `muted-foreground` color. This will always be a very desaturated color (grey at the moment).
- **Accent:** Used for interactive elements: Hovers, selected dropdown items, etc. Here too, accent is only used for the background, accent-foreground for text. If a muted color is needed for text refer to the `muted-foreground` color. This will always be a very desaturated color (grey at the moment).
- **Muted:** Used for inactive or less important elements. If it is less prominent than secondary, used muted (they only differ in their foreground color anyways). `muted-foreground` should be used for grey / lighter text.
- **Destructive:** Used as the name implies for elements and actions related to destructive events or errors. The destructive color comes in multiple shades.

---

- **Skill**: Use as `skill1`, `skill2`, ..., `skill7` to indicated the skill level / stick frequency that a user is achieving for a stickable. Note that there is no hyphen between `skill` and the number. This is done intentionally to allow for different shades of each color in the future. At the moment only the main shade is needed but if end up needing more shades during the development, feel free to add them (just have them be consistent and properly named, according to their shade).

---

- **Background / Foreground**: Used as the standard background and foreground (/text) colors for the entire app.
- **Border, Input, Card, Popover**: Their names speak for themselves. Please ask or open an issue if clarification is needed here.


# What if I need more colors?

If more colors are needed than the ones listed above and they don't need to be consistent across the entire app simply use the predefined TailwindCSS colors. A list of all of them with their names can be found [here](https://tailwindcss.com/docs/customizing-colors).

If another color is needed which needs to be consistent across the entire app we are open to adding one more color to the theme. For now we think that having just one color is serving us fairly well but if you disagree feel free to open an issue after reading [#309](https://github.com/bastislack/highline-freestyle/issues/309).