<!--
  GitHub profile README — Guilherme A. Held (@Guiheld)
  neofetch style, in the held.solutions palette, adapting to GitHub's light/dark mode.

  No <table> on purpose: GitHub forces borders on table cells, which would box the
  art + text. The two <picture> elements sit inline (side by side), no frame.

  Adapts via <picture> + prefers-color-scheme (same technique as Andrew6rant):
    · ASCII art  — transparent PNG recolored from Pictures/ascii-art.txt:
        ascii-art-dark.png  (cream #ede7d8, GitHub dark)
        ascii-art-light.png (dark  #16140f, GitHub light)
    · neofetch text — pictures/neofetch-{dark,light}.svg, exact site colors:
        light: ink #16140f on paper #ede7d8   ·   dark: ink #ede7d8 on paper #121212
        (the blinking "|" cursor is SMIL inside the SVG, so it animates on GitHub)
  Regenerate art with scratchpad/recolor_art.py, text with scratchpad/gen_cards.py.
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/ascii-art-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="pictures/ascii-art-light.png">
  <img alt="ASCII portrait of Guilherme Held" src="pictures/ascii-art-light.png" width="255">
</picture>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/neofetch-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="pictures/neofetch-light.svg">
  <img alt="Guilherme A. Held — neofetch" src="pictures/neofetch-light.svg" width="470">
</picture>

&nbsp;

[`held.solutions`](https://held.solutions)&nbsp; · &nbsp;[`in/guilherme-held`](https://www.linkedin.com/in/guilherme-held/)&nbsp; · &nbsp;[`@Guiheld`](https://github.com/Guiheld)

</div>
