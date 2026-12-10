---
icon: git-commit
order: 6
---
# v2.6

![](../../static/img/changelog/2.6.png)

**Release Date**: 2026-06-17
**Engine Version**: 5.8 and 5.9

---

## Scripts

- **Automatically generated labels**, for statements without a manually defined label, are now based on the script ID and the line content. Preserving labels across script edits.
- **Localization keys** now remain the same if the line is unchanged or has a manually defined label. This helps maintain consistency in localization files.

---

## Widgets

- The **Sprite Box** will find the animation by name automatically.

---

## Extras

- <span class="blueprint">(Blueprint)</span> Add the **Get Property Object** utility function
- <span class="blueprint">(Blueprint)</span> Add the **Get Parent Widget of Class** utility function
- <span class="cpp">(C++)</span> Add the **Find Parent Widget of Class** utility function

---

## Fixes

- Fixed an issue where the **Typewriter** would display a fallback character in the last position when the character is surrogate pair, such as emojis. This was caused by the character being split into two separate characters, resulting in an incorrect display.
- Fixed an issue where the **Target** object were not exposed to Blueprints because of an incorrect access specifier.

---

<br />
<br />

## <span class="warning">:icon-alert-fill: Breaking Changes</span>

==- <span class="warning">:icon-alert-fill:</span> Sprite Box Animations
Before updating, make sure the **Sprite Box** animations names match exactly, case sensitive, the name used in script. Otherwise, the animation will not be found.
===

---
