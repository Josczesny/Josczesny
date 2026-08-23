```svg
<svg xmlns="http://www.w3.org/2000/svg"
     width="920"
     height="420"
     viewBox="0 0 920 420">

<style>
  .bg { fill:#050505; }

  text {
    font-family:
      "JetBrains Mono",
      "Cascadia Code",
      "Fira Code",
      monospace;
    font-size:15px;
  }

  .prompt { fill:#b8cc52; }
  .host   { fill:#7aa2f7; }
  .text   { fill:#c7c7c7; }
  .dim    { fill:#707070; }
  .path   { fill:#89b4fa; }
  .good   { fill:#9ece6a; }
  .warn   { fill:#e0af68; }

  .cursor {
    fill:#d0d0d0;
    animation:blink .9s steps(1) infinite;
  }

  @keyframes blink {
    0%,48%   { opacity:1; }
    49%,100% { opacity:0; }
  }

  .block {
    opacity:0;
  }

  .b1 { animation:b1 14s linear infinite; }
  .b2 { animation:b2 14s linear infinite; }
  .b3 { animation:b3 14s linear infinite; }
  .b4 { animation:b4 14s linear infinite; }

  @keyframes b1 {
    0%,4%    { opacity:0 }
    5%,100%  { opacity:1 }
  }

  @keyframes b2 {
    0%,27%   { opacity:0 }
    28%,100% { opacity:1 }
  }

  @keyframes b3 {
    0%,51%   { opacity:0 }
    52%,100% { opacity:1 }
  }

  @keyframes b4 {
    0%,75%   { opacity:0 }
    76%,100% { opacity:1 }
  }

  .scan1 {
    animation:scan1 14s steps(1) infinite;
  }

  @keyframes scan1 {
    0%,75%   { opacity:0 }
    76%,78%  { opacity:1 }
    79%,81%  { opacity:0 }
    82%,84%  { opacity:1 }
    85%,87%  { opacity:0 }
    88%,90%  { opacity:1 }
    91%,100% { opacity:0 }
  }
</style>

<rect class="bg" width="920" height="420"/>

<!-- command 1 -->

<g class="block b1">

  <text x="25" y="38">
    <tspan class="prompt">[</tspan>
    <tspan class="host">jonas@arch</tspan>
    <tspan class="prompt"> </tspan>
    <tspan class="path">~</tspan>
    <tspan class="prompt">]$</tspan>
    <tspan class="text"> uname -srmo</tspan>
  </text>

  <text x="25" y="64" class="text">
    Linux 6.12.10-arch1-1 x86_64 GNU/Linux
  </text>

</g>


<!-- command 2 -->

<g class="block b2">

  <text x="25" y="105">
    <tspan class="prompt">[</tspan>
    <tspan class="host">jonas@arch</tspan>
    <tspan class="prompt"> </tspan>
    <tspan class="path">~</tspan>
    <tspan class="prompt">]$</tspan>
    <tspan class="text"> docker ps --format "table {{.Names}}\t{{.Status}}"</tspan>
  </text>

  <text x="25" y="131" class="dim">
    NAMES                 STATUS
  </text>

  <text x="25" y="155">
    <tspan class="text">api</tspan>
    <tspan dx="157" class="good">Up 3 hours</tspan>
  </text>

  <text x="25" y="179">
    <tspan class="text">postgres</tspan>
    <tspan dx="117" class="good">Up 3 hours</tspan>
  </text>

  <text x="25" y="203">
    <tspan class="text">worker</tspan>
    <tspan dx="133" class="good">Up 3 hours</tspan>
  </text>

</g>


<!-- command 3 -->

<g class="block b3">

  <text x="25" y="244">
    <tspan class="prompt">[</tspan>
    <tspan class="host">jonas@arch</tspan>
    <tspan class="prompt"> </tspan>
    <tspan class="path">~/lab</tspan>
    <tspan class="prompt">]$</tspan>
    <tspan class="text"> file sample.bin</tspan>
  </text>

  <text x="25" y="270">
    <tspan class="text">sample.bin: </tspan>
    <tspan class="warn">PE32+ executable (console) x86-64, for MS Windows</tspan>
  </text>

  <text x="25" y="302">
    <tspan class="prompt">[</tspan>
    <tspan class="host">jonas@arch</tspan>
    <tspan class="prompt"> </tspan>
    <tspan class="path">~/lab</tspan>
    <tspan class="prompt">]$</tspan>
    <tspan class="text"> sha256sum sample.bin</tspan>
  </text>

  <text x="25" y="328" class="dim">
    3b7f63a41b726916f11dd67e13c092a28ef58aa973b217f7417837029dce210a  sample.bin
  </text>

</g>


<!-- command 4 -->

<g class="block b4">

  <text x="25" y="368">
    <tspan class="prompt">[</tspan>
    <tspan class="host">jonas@arch</tspan>
    <tspan class="prompt"> </tspan>
    <tspan class="path">~/lab</tspan>
    <tspan class="prompt">]$</tspan>
    <tspan class="text"> xxd -l 16 sample.bin</tspan>
  </text>

  <text x="25" y="394" class="scan1">
    <tspan class="dim">00000000:</tspan>
    <tspan class="text"> 4d5a 9000 0300 0000 0400 0000 ffff 0000</tspan>
    <tspan class="dim">  MZ..............</tspan>
  </text>

</g>


<!-- active prompt -->

<text x="25" y="410">
  <tspan class="prompt">[</tspan>
  <tspan class="host">jonas@arch</tspan>
  <tspan class="prompt"> </tspan>
  <tspan class="path">~</tspan>
  <tspan class="prompt">]$</tspan>
</text>

<rect class="cursor"
      x="151"
      y="398"
      width="9"
      height="16"/>

</svg>
```

No `README.md`:

```html
<img src="./assets/terminal.svg" width="920">
```
