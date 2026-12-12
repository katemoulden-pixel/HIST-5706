# Copilot Chat Conversation Export: Rendering spells in Jekyll Markdown files

**User:** @katemoulden-pixel
**Thread URL:** https://github.com/copilot/c/dad5beab-f738-4928-a1bd-4e76976fc747

## @katemoulden-pixel

```
spells:
  cantrips:
    - name: Vicious Mockery
      link: https://open5e.com/spells/srd-2024_vicious-mockery
    - name: Dancing Lights
      link: https://open5e.com/spells/srd-2024_dancing-lights
    - name: Mage Hand
      link: https://open5e.com/spells/srd-2024_mage-hand
  lvl1:
    total_slots: 4
    slots_expended: 0
    learned:
      - name: Charm Person
        prepared: true
        link: https://open5e.com/spells/srd-2024_charm-person
      - name: Color spray
        prepared: true
        link: https://open5e.com/spells/srd-2024_color-spray
      - name: Dissonant Whispers
        prepared: true
        link: https://open5e.com/spells/srd-2024_dissonant-whispers
      - name: Healing Word
        prepared: true
        link: https://open5e.com/spells/srd-2024_healing-word
      - name: Faerie Fire
        prepared: true
        link: https://open5e.com/spells/srd-2024_faerie-fire
  lvl2:
    total_slots: 3
    slots_expended: 0
    learned:
      - name: Blindness/Deafness
        prepared: true
        link: https://open5e.com/spells/srd-2024_blindnessdeafness
      - name: See Invisibility
        prepared: ture
        link: https://open5e.com/spells/srd-2024_see-invisibility
```
how do I turn this into html: 

## Copilot

If you want a static HTML version of that spells section, you can turn the YAML lists into headings, links, and lists like this:

```html name=spells.html
<section class="spells">
  <h2>Spells</h2>

  <h3>Cantrips</h3>
  <ul>
    <li><a href="https://open5e.com/spells/srd-2024_vicious-mockery">Vicious Mockery</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_dancing-lights">Dancing Lights</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_mage-hand">Mage Hand</a></li>
  </ul>

  <h3>Level 1 <small>(4 slots; 0 expended)</small></h3>
  <ul>
    <li><a href="https://open5e.com/spells/srd-2024_charm-person">Charm Person</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_color-spray">Color spray</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_dissonant-whispers">Dissonant Whispers</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_healing-word">Healing Word</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_faerie-fire">Faerie Fire</a></li>
  </ul>

  <h3>Level 2 <small>(3 slots; 0 expended)</small></h3>
  <ul>
    <li><a href="https://open5e.com/spells/srd-2024_blindnessdeafness">Blindness/Deafness</a></li>
    <li><a href="https://open5e.com/spells/srd-2024_see-invisibility">See Invisibility</a></li>
  </ul>
</section>
```

Your file appears to use Jekyll (`layout: character`), so the YAML is data that the layout can render as HTML. Also, change `prepared: ture` to `prepared: true` in the YAML—the current value is a typo.

## @katemoulden-pixel

How do I make it so I can the section be filled in on individual markdown files?

## Copilot

Keep the spell data in each character file’s YAML front matter, and put the rendering code in the shared Jekyll layout, likely `_layouts/character.html`. Then each Markdown file supplies its own spells, while the layout turns them into HTML.

Your character file already has the right general structure. Fix `prepared: ture` to `prepared: true`, then add a Liquid section like this to `_layouts/character.html` where you want the spells to appear:

```liquid name=_layouts/character.html
{% assign spells = page.spells %}
{% if spells %}
<section class="spells">
  <h2>Spells</h2>

  {% if spells.cantrips.size > 0 %}
    <h3>Cantrips</h3>
    <ul>
      {% for spell in spells.cantrips %}
        <li><a href="{{ spell.link | escape }}">{{ spell.name | escape }}</a></li>
      {% endfor %}
    </ul>
  {% endif %}

  {% if spells.lvl1.learned.size > 0 %}
    <h3>Level 1 <small>({{ spells.lvl1.total_slots }} slots; {{ spells.lvl1.slots_expended }} expended)</small></h3>
    <ul>
      {% for spell in spells.lvl1.learned %}
        <li>
          <a href="{{ spell.link | escape }}">{{ spell.name | escape }}</a>
          {% if spell.prepared %}<span>(prepared)</span>{% endif %}
        </li>
      {% endfor %}
    </ul>
  {% endif %}

  {% if spells.lvl2.learned.size > 0 %}
    <h3>Level 2 <small>({{ spells.lvl2.total_slots }} slots; {{ spells.lvl2.slots_expended }} expended)</small></h3>
    <ul>
      {% for spell in spells.lvl2.learned %}
        <li>
          <a href="{{ spell.link | escape }}">{{ spell.name | escape }}</a>
          {% if spell.prepared %}<span>(prepared)</span>{% endif %}
        </li>
      {% endfor %}
    </ul>
  {% endif %}
</section>
{% endif %}
```

For another character, fill in that character’s own `spells:` block in its Markdown front matter. The shared layout will render its lists and slot counts automatically. If your layout has a different filename, add the Liquid section to the layout named by that file’s `layout:` value.

## @katemoulden-pixel

Thank you I will try this

## Copilot

You're welcome. If it does not render as expected, compare your layout changes with the live Jekyll build and fix the YAML typo `prepared: ture` while testing.
