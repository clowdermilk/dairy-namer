---
name: dairy-namer
description: Generate dairy-themed project code names (cheeses, milks, yogurts, ice creams, butter, cream, etc.). Use this skill whenever the user asks for a project name, code name, or wants to name something using the dairy naming convention. Also trigger when the user says things like "name my project", "I need a dairy name", "what should I call this project", "give me a code name", or references the dairy naming scheme in any way. This skill tracks previously used names to avoid duplicates.
---

# Dairy Project Namer

Generate unique, dairy-themed code names for projects. Names come from the full world of dairy: cheeses, milks, yogurts, ice creams, butters, creams, curds, and fermented dairy products from every culture.

## How It Works

1. **Check the used names list** at `references/used-names.md` in this skill's directory. Every name listed there is OFF LIMITS.
2. **Generate candidate names** from the dairy universe. Think broadly: aged cheeses, fresh cheeses, regional milks, frozen desserts, cultured dairy, butter varieties, cream types, and international dairy products.
3. **If the user described their project**, pick names that evoke a quality of the project. Match on vibes, not literal meaning. For example, a robust infrastructure project might get "Gruyere" (strong, complex, ages well), while a lightweight utility might get "Ricotta" (simple, fresh, versatile). A sweet customer-facing app might get "Gelato." Use your judgment creatively.
4. **If no project context is given**, just pick a good unused name.
5. **Return the requested number of names** (default: 1, max: 10), ranked best-to-worst.
6. **After the user selects a name**, append it to `references/used-names.md` so it won't be reused.

## Output Format

For a single name (default):
```
🧀 **Brie**
A soft, elegant French cheese -- fits a polished, user-facing product.
```

For multiple names (when the user asks for more than one):
```
1. 🧀 **Brie** -- Soft, elegant French cheese. Great for a polished, user-facing product.
2. 🥛 **Oat Milk** -- Modern, approachable. Fits a lightweight developer tool.
3. 🍦 **Stracciatella** -- Italian gelato with chocolate shards. For something with delightful hidden depth.
```

Each suggestion gets a one-liner explaining why it fits (or if no project context was given, a short flavor description of the dairy product).

## Emoji Guide

Use these to visually tag the dairy category:
- 🧀 Cheese
- 🥛 Milk (dairy or alt-milk)
- 🍦 Ice cream / Gelato / Frozen
- 🫕 Fondue / Melted cheese dishes
- 🧈 Butter / Ghee
- 🥣 Yogurt / Kefir / Cultured dairy
- 🍮 Custard / Pudding / Flan
- 🧴 Cream / Creme fraiche

## Name Selection Strategy

When project details ARE provided, rank candidates using these lenses:
- **Character match**: Does the dairy product's personality mirror the project? (e.g., "Parmesan" = foundational, essential, improves everything it touches)
- **Sound and feel**: Does the name sound good as a project name? Short or punchy names tend to work better. "Gouda" rolls off the tongue; "Emmentaler" is a mouthful.
- **Memorability**: Unique or evocative names beat generic ones. "Manchego" beats "Cheddar."
- **Avoiding confusion**: Don't pick names that overlap with well-known tech products or frameworks.

When project details are NOT provided, prioritize sound/feel and memorability.

## Managing Used Names

The file `references/used-names.md` tracks every name that has been claimed. The format is:

```markdown
# Used Dairy Project Names

| Name | Date Added |
|------|------------|
| Swiss | 2025-01-01 |
| Milk | 2025-01-01 |
| Almond Milk | 2025-01-01 |
```

**Before suggesting any name**, read this file and confirm the name is not already listed (case-insensitive check). After the user confirms a name, append a new row with today's date.

## Dairy Inspiration Categories

Draw from ALL of these, not just common cheeses:

- **Hard cheeses**: Parmesan, Pecorino, Gruyere, Manchego, Comte, Asiago, Gouda (aged)
- **Soft cheeses**: Brie, Camembert, Burrata, Mascarpone, Chevre, Taleggio
- **Fresh cheeses**: Ricotta, Mozzarella, Paneer, Queso Fresco, Cottage, Cream Cheese, Halloumi
- **Blue cheeses**: Roquefort, Gorgonzola, Stilton, Cambozola, Danish Blue
- **Washed-rind**: Epoisses, Limburger, Munster, Reblochon
- **Milks**: Whole Milk, Oat Milk, Coconut Milk, Almond Milk, Cashew Milk, Buttermilk, Condensed, Evaporated, Raw Milk, Goat Milk
- **Yogurts**: Greek Yogurt, Skyr, Labneh, Kefir, Lassi, Ayran, Dahi
- **Ice cream & frozen**: Gelato, Sorbet, Semifreddo, Kulfi, Mochi Ice Cream, Spumoni, Stracciatella, Tartufo
- **Butter & ghee**: Cultured Butter, Ghee, Brown Butter, Clarified Butter, Beurre Noisette
- **Cream**: Heavy Cream, Clotted Cream, Creme Fraiche, Sour Cream, Whipped Cream, Double Cream
- **Custard & pudding**: Flan, Panna Cotta, Creme Brulee, Dulce de Leche, Tres Leches
- **Other**: Fondue, Raclette, Quark, Curd, Whey, Colostrum, Casein

This list is a starting point, not a limit. Obscure regional dairy products are encouraged as they make great project names.
