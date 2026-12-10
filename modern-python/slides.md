---
marp: true
title: "Modern Python: мой ящик с инструментами"
author: "Артур Шириев"
lang: ru
size: 16:9
paginate: true
footer: modern-python.org
style: |
  section {
    --slate: hsl(232 15% 14%);
    --panel: hsl(232 15% 18%);
    --cream: #f4f1e8;
    --mint: #7fb79f;
    --gold: #f0b528;
    --muted: #bec2cb;
    --line: #444854;
    background: var(--slate);
    color: var(--cream);
    font-family: "Helvetica Neue", Arial, sans-serif;
    font-size: 30px;
    line-height: 1.34;
    padding: 64px 90px 78px;
    align-content: start;
  }
  section h1, section h2, section h3, section p, section ul { color: inherit; }
  section h1 { font-size: 52px; line-height: 1.12; letter-spacing: -0.035em; margin: 0 0 28px; }
  section h6 { font-size: 20px; color: var(--muted); font-weight: 400; margin: 24px 0 0; }
  section p { margin: 0 0 18px; }
  section p:last-of-type { margin-bottom: 0; }
  section ul { margin: 0; padding-left: 35px; }
  section li { margin-bottom: 13px; }
  section li::marker { color: var(--mint); }
  section a { color: var(--mint); text-decoration-color: #60937d; text-underline-offset: .15em; }
  section strong { color: var(--cream); }
  section:not(.cover)::before {
    content: "";
    position: absolute;
    left: 90px;
    bottom: 24px;
    width: 23px;
    height: 23px;
    background: url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIiByb2xlPSJpbWciIGFyaWEtbGFiZWw9Ik1vZGVybiBQeXRob24iPjxwYXRoIGQ9Ik0xNSA2OCBMMTUgMTUgTDY4IDE1IiBmaWxsPSJub25lIiBzdHJva2U9IiNmNGYxZTgiIHN0cm9rZS13aWR0aD0iMTEiIHN0cm9rZS1saW5lY2FwPSJidXR0IiBzdHJva2UtbGluZWpvaW49Im1pdGVyIi8+PHJlY3QgeD0iNjEiIHk9IjgiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgcng9IjIiIGZpbGw9IiNmNGYxZTgiLz48cG9seWdvbiBwb2ludHM9IjkuNSw2NiAyMC41LDY2IDIwLjUsNjggOS41LDc5IiBmaWxsPSIjZjRmMWU4Ii8+PHBhdGggZD0iTTg1IDMyIEw4NSA4NSBMMzIgODUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2YwYjUyOCIgc3Ryb2tlLXdpZHRoPSIxMSIgc3Ryb2tlLWxpbmVjYXA9ImJ1dHQiIHN0cm9rZS1saW5lam9pbj0ibWl0ZXIiLz48cmVjdCB4PSIyNSIgeT0iNzgiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgcng9IjIiIGZpbGw9IiNmMGI1MjgiLz48cG9seWdvbiBwb2ludHM9IjkwLjUsMzQgNzkuNSwzNCA3OS41LDMyIDkwLjUsMjEiIGZpbGw9IiNmMGI1MjgiLz48cG9seWxpbmUgcG9pbnRzPSI0NSw0MCA1Nyw1MCA0NSw2MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZjBiNTI4IiBzdHJva2Utd2lkdGg9IjYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPgo=") center / contain no-repeat;
  }
  section footer { left: 123px; bottom: 26px; color: var(--muted); font-size: 15px; }
  section::after { right: 90px; bottom: 26px; color: var(--muted); font-size: 16px; }
  section code { font-family: "SF Mono", Menlo, Consolas, monospace; color: var(--cream); font-size: .79em; }
  section :not(pre) > code { background-color: var(--panel); padding: 0.1em 0.25em; }
  section pre {
    background: var(--panel);
    border: 1px solid var(--line);
    border-left: 4px solid var(--mint);
    border-radius: 8px;
    padding: 23px 26px;
    margin: 12px 0 0;
    font-size: 25px;
    line-height: 1.38;
    white-space: pre;
  }
  section pre code { background: transparent; padding: 0; font-size: inherit; line-height: inherit; }
  section pre .hljs-keyword, section pre .hljs-meta, section pre .hljs-built_in { color: #f3bb57; }
  section pre .hljs-string, section pre .hljs-subst { color: #acd9bc; }
  section pre .hljs-title, section pre .hljs-attr, section pre .hljs-type { color: #9dc8f0; }
  section pre .hljs-number, section pre .hljs-literal { color: #f5b5c8; }
  section pre .hljs-comment { color: #a7acb9; }
  section.dense { padding-bottom: 60px; }
  section.dense h1 { font-size: 47px; margin-bottom: 12px; }
  section.dense pre { font-size: 21px; line-height: 1.2; margin-top: 6px; padding-block: 14px; }
  section table { display: table; width: 100%; border-collapse: collapse; margin: 0; font-size: 28px; }
  section table tr, section table tr:nth-child(even) { background: transparent; border: 0; }
  section table th, section table td {
    border: 0;
    border-bottom: 1px solid var(--line);
    padding: 15px 20px 15px 0;
    text-align: left;
    vertical-align: middle;
  }
  section table th { color: var(--muted); font-weight: 500; font-size: 21px; }
  section table + ul { margin-top: 16px; }
  section.metrics table { table-layout: fixed; }
  section.metrics table td { color: var(--gold); font-weight: 650; font-size: 74px; line-height: 1.1; }
  section.metrics table td, section.metrics table th { border-bottom: 0; }
  section.metrics table th { border-bottom: 1px solid var(--line); padding-bottom: 17px; }
  section.metrics h6 { margin-top: 21px; }
  section.base-stack table { width: 535px; }
  section.sticker-side { padding-right: 425px; }
  section img[src^="assets/sticker-"] {
    position: absolute;
    top: 165px;
    right: 90px;
    width: 300px;
  }
  section.metrics img[src^="assets/sticker-"] { top: 378px; left: 365px; width: 265px; }
  section.code-focus img[src^="assets/sticker-"] { top: 385px; width: 265px; }
  section.cover {
    background-image: url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIiByb2xlPSJpbWciIGFyaWEtbGFiZWw9Ik1vZGVybiBQeXRob24iPjxwYXRoIGQ9Ik0xNSA2OCBMMTUgMTUgTDY4IDE1IiBmaWxsPSJub25lIiBzdHJva2U9IiNmNGYxZTgiIHN0cm9rZS13aWR0aD0iMTEiIHN0cm9rZS1saW5lY2FwPSJidXR0IiBzdHJva2UtbGluZWpvaW49Im1pdGVyIi8+PHJlY3QgeD0iNjEiIHk9IjgiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgcng9IjIiIGZpbGw9IiNmNGYxZTgiLz48cG9seWdvbiBwb2ludHM9IjkuNSw2NiAyMC41LDY2IDIwLjUsNjggOS41LDc5IiBmaWxsPSIjZjRmMWU4Ii8+PHBhdGggZD0iTTg1IDMyIEw4NSA4NSBMMzIgODUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2YwYjUyOCIgc3Ryb2tlLXdpZHRoPSIxMSIgc3Ryb2tlLWxpbmVjYXA9ImJ1dHQiIHN0cm9rZS1saW5lam9pbj0ibWl0ZXIiLz48cmVjdCB4PSIyNSIgeT0iNzgiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxNCIgcng9IjIiIGZpbGw9IiNmMGI1MjgiLz48cG9seWdvbiBwb2ludHM9IjkwLjUsMzQgNzkuNSwzNCA3OS41LDMyIDkwLjUsMjEiIGZpbGw9IiNmMGI1MjgiLz48cG9seWxpbmUgcG9pbnRzPSI0NSw0MCA1Nyw1MCA0NSw2MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZjBiNTI4IiBzdHJva2Utd2lkdGg9IjYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPgo="), radial-gradient(ellipse at 86% 54%, #284438 0%, var(--slate) 57%);
    background-repeat: no-repeat;
    background-position: right 100px center, center;
    background-size: 320px 320px, cover;
  }
  section.cover h1 { font-size: 94px; max-width: 710px; margin-bottom: 12px; }
  section.cover h1 + p { color: var(--mint); font-size: 47px; font-weight: 600; margin-bottom: 46px; }
  section.cover p { font-size: 27px; color: var(--muted); }
  section.cover p strong { font-size: 34px; }
  section.closing {
    background-image: url("data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0nMS4wJyBlbmNvZGluZz0nVVRGLTgnPz4KPHN2ZyB3aWR0aD0iMzNtbSIgaGVpZ2h0PSIzM21tIiB2ZXJzaW9uPSIxLjEiIHZpZXdCb3g9IjAgMCAzMyAzMyIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCBmaWxsPSJ3aGl0ZSIgeD0iMCIgeT0iMCIgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgLz48cGF0aCBkPSJNNCw0SDVWNUg0ek01LDRINlY1SDV6TTYsNEg3VjVINnpNNyw0SDhWNUg3ek04LDRIOVY1SDh6TTksNEgxMFY1SDl6TTEwLDRIMTFWNUgxMHpNMTQsNEgxNVY1SDE0ek0xOSw0SDIwVjVIMTl6TTIyLDRIMjNWNUgyMnpNMjMsNEgyNFY1SDIzek0yNCw0SDI1VjVIMjR6TTI1LDRIMjZWNUgyNXpNMjYsNEgyN1Y1SDI2ek0yNyw0SDI4VjVIMjd6TTI4LDRIMjlWNUgyOHpNNCw1SDVWNkg0ek0xMCw1SDExVjZIMTB6TTEyLDVIMTNWNkgxMnpNMTQsNUgxNVY2SDE0ek0xNyw1SDE4VjZIMTd6TTE4LDVIMTlWNkgxOHpNMTksNUgyMFY2SDE5ek0yMCw1SDIxVjZIMjB6TTIyLDVIMjNWNkgyMnpNMjgsNUgyOVY2SDI4ek00LDZINVY3SDR6TTYsNkg3VjdINnpNNyw2SDhWN0g3ek04LDZIOVY3SDh6TTEwLDZIMTFWN0gxMHpNMTQsNkgxNVY3SDE0ek0xNiw2SDE3VjdIMTZ6TTE4LDZIMTlWN0gxOHpNMjAsNkgyMVY3SDIwek0yMiw2SDIzVjdIMjJ6TTI0LDZIMjVWN0gyNHpNMjUsNkgyNlY3SDI1ek0yNiw2SDI3VjdIMjZ6TTI4LDZIMjlWN0gyOHpNNCw3SDVWOEg0ek02LDdIN1Y4SDZ6TTcsN0g4VjhIN3pNOCw3SDlWOEg4ek0xMCw3SDExVjhIMTB6TTEzLDdIMTRWOEgxM3pNMTUsN0gxNlY4SDE1ek0xNiw3SDE3VjhIMTZ6TTE4LDdIMTlWOEgxOHpNMjAsN0gyMVY4SDIwek0yMiw3SDIzVjhIMjJ6TTI0LDdIMjVWOEgyNHpNMjUsN0gyNlY4SDI1ek0yNiw3SDI3VjhIMjZ6TTI4LDdIMjlWOEgyOHpNNCw4SDVWOUg0ek02LDhIN1Y5SDZ6TTcsOEg4VjlIN3pNOCw4SDlWOUg4ek0xMCw4SDExVjlIMTB6TTEyLDhIMTNWOUgxMnpNMTMsOEgxNFY5SDEzek0xNCw4SDE1VjlIMTR6TTE2LDhIMTdWOUgxNnpNMTcsOEgxOFY5SDE3ek0xOCw4SDE5VjlIMTh6TTE5LDhIMjBWOUgxOXpNMjIsOEgyM1Y5SDIyek0yNCw4SDI1VjlIMjR6TTI1LDhIMjZWOUgyNXpNMjYsOEgyN1Y5SDI2ek0yOCw4SDI5VjlIMjh6TTQsOUg1VjEwSDR6TTEwLDlIMTFWMTBIMTB6TTEzLDlIMTRWMTBIMTN6TTE1LDlIMTZWMTBIMTV6TTE3LDlIMThWMTBIMTd6TTE5LDlIMjBWMTBIMTl6TTIyLDlIMjNWMTBIMjJ6TTI4LDlIMjlWMTBIMjh6TTQsMTBINVYxMUg0ek01LDEwSDZWMTFINXpNNiwxMEg3VjExSDZ6TTcsMTBIOFYxMUg3ek04LDEwSDlWMTFIOHpNOSwxMEgxMFYxMUg5ek0xMCwxMEgxMVYxMUgxMHpNMTIsMTBIMTNWMTFIMTJ6TTE0LDEwSDE1VjExSDE0ek0xNiwxMEgxN1YxMUgxNnpNMTgsMTBIMTlWMTFIMTh6TTIwLDEwSDIxVjExSDIwek0yMiwxMEgyM1YxMUgyMnpNMjMsMTBIMjRWMTFIMjN6TTI0LDEwSDI1VjExSDI0ek0yNSwxMEgyNlYxMUgyNXpNMjYsMTBIMjdWMTFIMjZ6TTI3LDEwSDI4VjExSDI3ek0yOCwxMEgyOVYxMUgyOHpNMTMsMTFIMTRWMTJIMTN6TTE1LDExSDE2VjEySDE1ek0xNywxMUgxOFYxMkgxN3pNMTksMTFIMjBWMTJIMTl6TTQsMTJINVYxM0g0ek02LDEySDdWMTNINnpNOCwxMkg5VjEzSDh6TTEwLDEySDExVjEzSDEwek0xMywxMkgxNFYxM0gxM3pNMTYsMTJIMTdWMTNIMTZ6TTE3LDEySDE4VjEzSDE3ek0yNCwxMkgyNVYxM0gyNHpNMjcsMTJIMjhWMTNIMjd6TTQsMTNINVYxNEg0ek01LDEzSDZWMTRINXpNNiwxM0g3VjE0SDZ6TTcsMTNIOFYxNEg3ek04LDEzSDlWMTRIOHpNOSwxM0gxMFYxNEg5ek0xMSwxM0gxMlYxNEgxMXpNMTMsMTNIMTRWMTRIMTN6TTE2LDEzSDE3VjE0SDE2ek0yMCwxM0gyMVYxNEgyMHpNMjEsMTNIMjJWMTRIMjF6TTIyLDEzSDIzVjE0SDIyek0yOCwxM0gyOVYxNEgyOHpNNSwxNEg2VjE1SDV6TTYsMTRIN1YxNUg2ek03LDE0SDhWMTVIN3pNOCwxNEg5VjE1SDh6TTEwLDE0SDExVjE1SDEwek0xMSwxNEgxMlYxNUgxMXpNMTUsMTRIMTZWMTVIMTV6TTE3LDE0SDE4VjE1SDE3ek0yMSwxNEgyMlYxNUgyMXpNMjMsMTRIMjRWMTVIMjN6TTI0LDE0SDI1VjE1SDI0ek0yNiwxNEgyN1YxNUgyNnpNMjcsMTRIMjhWMTVIMjd6TTI4LDE0SDI5VjE1SDI4ek00LDE1SDVWMTZINHpNNSwxNUg2VjE2SDV6TTYsMTVIN1YxNkg2ek04LDE1SDlWMTZIOHpNOSwxNUgxMFYxNkg5ek0xMSwxNUgxMlYxNkgxMXpNMTIsMTVIMTNWMTZIMTJ6TTEzLDE1SDE0VjE2SDEzek0xNiwxNUgxN1YxNkgxNnpNMTcsMTVIMThWMTZIMTd6TTE4LDE1SDE5VjE2SDE4ek0xOSwxNUgyMFYxNkgxOXpNMjAsMTVIMjFWMTZIMjB6TTIyLDE1SDIzVjE2SDIyek0yNCwxNUgyNVYxNkgyNHpNMjcsMTVIMjhWMTZIMjd6TTYsMTZIN1YxN0g2ek04LDE2SDlWMTdIOHpNMTAsMTZIMTFWMTdIMTB6TTExLDE2SDEyVjE3SDExek0xMywxNkgxNFYxN0gxM3pNMTYsMTZIMTdWMTdIMTZ6TTE3LDE2SDE4VjE3SDE3ek0xOSwxNkgyMFYxN0gxOXpNMjAsMTZIMjFWMTdIMjB6TTIxLDE2SDIyVjE3SDIxek0yMiwxNkgyM1YxN0gyMnpNMjUsMTZIMjZWMTdIMjV6TTI3LDE2SDI4VjE3SDI3ek0yOCwxNkgyOVYxN0gyOHpNNiwxN0g3VjE4SDZ6TTcsMTdIOFYxOEg3ek04LDE3SDlWMThIOHpNOSwxN0gxMFYxOEg5ek0xMiwxN0gxM1YxOEgxMnpNMTUsMTdIMTZWMThIMTV6TTIxLDE3SDIyVjE4SDIxek0yMiwxN0gyM1YxOEgyMnpNMjUsMTdIMjZWMThIMjV6TTI4LDE3SDI5VjE4SDI4ek00LDE4SDVWMTlINHpNNiwxOEg3VjE5SDZ6TTgsMThIOVYxOUg4ek05LDE4SDEwVjE5SDl6TTEwLDE4SDExVjE5SDEwek0xMSwxOEgxMlYxOUgxMXpNMTMsMThIMTRWMTlIMTN6TTE0LDE4SDE1VjE5SDE0ek0xNywxOEgxOFYxOUgxN3pNMjAsMThIMjFWMTlIMjB6TTIxLDE4SDIyVjE5SDIxek0yMiwxOEgyM1YxOUgyMnpNMjMsMThIMjRWMTlIMjN6TTI2LDE4SDI3VjE5SDI2ek0yNywxOEgyOFYxOUgyN3pNMjgsMThIMjlWMTlIMjh6TTUsMTlINlYyMEg1ek03LDE5SDhWMjBIN3pNOCwxOUg5VjIwSDh6TTExLDE5SDEyVjIwSDExek0xMywxOUgxNFYyMEgxM3pNMTYsMTlIMTdWMjBIMTZ6TTE3LDE5SDE4VjIwSDE3ek0yMCwxOUgyMVYyMEgyMHpNMjEsMTlIMjJWMjBIMjF6TTI0LDE5SDI1VjIwSDI0ek0yNywxOUgyOFYyMEgyN3pNNCwyMEg1VjIxSDR6TTksMjBIMTBWMjFIOXpNMTAsMjBIMTFWMjFIMTB6TTE1LDIwSDE2VjIxSDE1ek0xNiwyMEgxN1YyMUgxNnpNMTcsMjBIMThWMjFIMTd6TTE4LDIwSDE5VjIxSDE4ek0xOSwyMEgyMFYyMUgxOXpNMjAsMjBIMjFWMjFIMjB6TTIxLDIwSDIyVjIxSDIxek0yMiwyMEgyM1YyMUgyMnpNMjMsMjBIMjRWMjFIMjN6TTI0LDIwSDI1VjIxSDI0ek0yNSwyMEgyNlYyMUgyNXpNMTIsMjFIMTNWMjJIMTJ6TTEzLDIxSDE0VjIySDEzek0xOSwyMUgyMFYyMkgxOXpNMjAsMjFIMjFWMjJIMjB6TTI0LDIxSDI1VjIySDI0ek0yNSwyMUgyNlYyMkgyNXpNMjcsMjFIMjhWMjJIMjd6TTI4LDIxSDI5VjIySDI4ek00LDIySDVWMjNINHpNNSwyMkg2VjIzSDV6TTYsMjJIN1YyM0g2ek03LDIySDhWMjNIN3pNOCwyMkg5VjIzSDh6TTksMjJIMTBWMjNIOXpNMTAsMjJIMTFWMjNIMTB6TTEzLDIySDE0VjIzSDEzek0xNywyMkgxOFYyM0gxN3pNMTksMjJIMjBWMjNIMTl6TTIwLDIySDIxVjIzSDIwek0yMiwyMkgyM1YyM0gyMnpNMjQsMjJIMjVWMjNIMjR6TTI1LDIySDI2VjIzSDI1ek0yNywyMkgyOFYyM0gyN3pNMjgsMjJIMjlWMjNIMjh6TTQsMjNINVYyNEg0ek0xMCwyM0gxMVYyNEgxMHpNMTMsMjNIMTRWMjRIMTN6TTE0LDIzSDE1VjI0SDE0ek0xNiwyM0gxN1YyNEgxNnpNMTcsMjNIMThWMjRIMTd6TTIwLDIzSDIxVjI0SDIwek0yNCwyM0gyNVYyNEgyNHpNMjUsMjNIMjZWMjRIMjV6TTI3LDIzSDI4VjI0SDI3ek0yOCwyM0gyOVYyNEgyOHpNNCwyNEg1VjI1SDR6TTYsMjRIN1YyNUg2ek03LDI0SDhWMjVIN3pNOCwyNEg5VjI1SDh6TTEwLDI0SDExVjI1SDEwek0xMiwyNEgxM1YyNUgxMnpNMTMsMjRIMTRWMjVIMTN6TTE2LDI0SDE3VjI1SDE2ek0xNywyNEgxOFYyNUgxN3pNMjAsMjRIMjFWMjVIMjB6TTIxLDI0SDIyVjI1SDIxek0yMiwyNEgyM1YyNUgyMnpNMjMsMjRIMjRWMjVIMjN6TTI0LDI0SDI1VjI1SDI0ek0yNSwyNEgyNlYyNUgyNXpNNCwyNUg1VjI2SDR6TTYsMjVIN1YyNkg2ek03LDI1SDhWMjZIN3pNOCwyNUg5VjI2SDh6TTEwLDI1SDExVjI2SDEwek0xNCwyNUgxNVYyNkgxNHpNMTYsMjVIMTdWMjZIMTZ6TTE5LDI1SDIwVjI2SDE5ek0yMCwyNUgyMVYyNkgyMHpNMjMsMjVIMjRWMjZIMjN6TTI0LDI1SDI1VjI2SDI0ek0yNSwyNUgyNlYyNkgyNXpNMjYsMjVIMjdWMjZIMjZ6TTQsMjZINVYyN0g0ek02LDI2SDdWMjdINnpNNywyNkg4VjI3SDd6TTgsMjZIOVYyN0g4ek0xMCwyNkgxMVYyN0gxMHpNMTIsMjZIMTNWMjdIMTJ6TTEzLDI2SDE0VjI3SDEzek0xNCwyNkgxNVYyN0gxNHpNMTYsMjZIMTdWMjdIMTZ6TTE3LDI2SDE4VjI3SDE3ek0yMCwyNkgyMVYyN0gyMHpNMjQsMjZIMjVWMjdIMjR6TTI4LDI2SDI5VjI3SDI4ek00LDI3SDVWMjhINHpNMTAsMjdIMTFWMjhIMTB6TTE3LDI3SDE4VjI4SDE3ek0xOCwyN0gxOVYyOEgxOHpNMjAsMjdIMjFWMjhIMjB6TTI0LDI3SDI1VjI4SDI0ek0yNSwyN0gyNlYyOEgyNXpNMjcsMjdIMjhWMjhIMjd6TTQsMjhINVYyOUg0ek01LDI4SDZWMjlINXpNNiwyOEg3VjI5SDZ6TTcsMjhIOFYyOUg3ek04LDI4SDlWMjlIOHpNOSwyOEgxMFYyOUg5ek0xMCwyOEgxMVYyOUgxMHpNMTIsMjhIMTNWMjlIMTJ6TTEzLDI4SDE0VjI5SDEzek0xNCwyOEgxNVYyOUgxNHpNMTcsMjhIMThWMjlIMTd6TTE5LDI4SDIwVjI5SDE5ek0yMCwyOEgyMVYyOUgyMHpNMjEsMjhIMjJWMjlIMjF6TTIyLDI4SDIzVjI5SDIyek0yMywyOEgyNFYyOUgyM3pNMjcsMjhIMjhWMjlIMjd6TTI4LDI4SDI5VjI5SDI4eiIgaWQ9InFyLXBhdGgiIGZpbGw9IiMwMDAwMDAiIGZpbGwtb3BhY2l0eT0iMSIgZmlsbC1ydWxlPSJub256ZXJvIiBzdHJva2U9Im5vbmUiIC8+PC9zdmc+"), radial-gradient(ellipse at 88% 55%, #284438 0%, var(--slate) 59%);
    background-repeat: no-repeat;
    background-position: right 90px center, center;
    background-size: 216px 216px, cover;
    padding-right: 385px;
  }
  section.closing h1 { font-size: 57px; margin-bottom: 16px; }
  section.closing ul { margin-top: 16px; padding-left: 0; list-style: none; font-size: 26px; }
  section.closing li { margin: 6px 0; }
  section.cover, section.closing { align-content: center; }
  section.cover { background-position: right 135px top 92px, center; background-size: 180px 180px, cover; }
  section.cover img[src^="assets/sticker-"] { top: 295px; right: 90px; }
  section.base-stack img[src^="assets/sticker-"] { top: 150px; width: 360px; }
  section.closing { background-position: right 110px top 105px, center; }
  section.closing img[src^="assets/sticker-"] { top: 350px; width: 260px; }
  section.package h1 { color: var(--mint); }
  section p + table { margin-top: 15px; }
  section.code-focus pre code {
    display: block;
    background-image: linear-gradient(rgb(127 183 159 / 14%), rgb(127 183 159 / 14%));
    background-origin: content-box;
    background-clip: padding-box;
    background-repeat: no-repeat;
    background-size: 100% calc(var(--focus-count, 1) * 1lh);
    background-position: left 0 top calc((var(--focus-line) - 1) * 1lh);
  }
  section.focus-3 { --focus-line: 3; }
  section.focus-4-5 { --focus-line: 4; --focus-count: 2; }
  section.focus-5 { --focus-line: 5; }
  section.focus-5-6 { --focus-line: 5; --focus-count: 2; }
  section.focus-10-11 { --focus-line: 10; --focus-count: 2; }
  section.focus-11 { --focus-line: 11; }
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Modern Python

Мой ящик с инструментами

**Артур Шириев**

![Всё своё. Даже баги.](assets/sticker-cover.png)

<!--
- Меня зовут Артур, техлид в одном банке, но больше половины времени занимаюсь разработкой.
- Волнительно выступать перед живыми людьми, обычно общаюсь со своим ноутбуком
- Вначале хочу задать пару вопросов
- Поднимите руку, кто знает, что такое transactional outbox. А кто применял в реальном проекте?
- А теперь поднимите руку, кто знает, что такое circuit breaker. А кто применял в реальном проекте?
- Оба паттерна понадобились в рабочих сервисах и их можно реализовать инструментами из modern-python
-->

---

<!-- _class: metrics -->

# На чем обкатывается

| Python-сервисов | RPS в среднем | RPS в пике | MPS в среднем |
| :--- | :--- | :--- | :--- |
| 37 | 150 | 500+ | 500 |

###### Данные за ноябрь

![Починил. Осталось 36.](assets/sticker-scale.png)

<!--
- Вот собственно из-за чего эти инструменты появляются.
- В проекте много как асинхронного взаимодействия через очереди, так и синхронного через HTTP.
- И часто приходится решать одни и те же проблемы в разных сервисах
- и хочется переиспользовать готовые решения без копирования
-->

---

<!-- _class: base-stack -->

# База

| Что нужно сервису | На чём работает |
| :--- | :--- |
| HTTP API | **Litestar** |
| Сообщения в Kafka | **FastStream** с aiokafka |
| Работа с PostgreSQL | **SQLAlchemy** и asyncpg |

![Это несущая зависимость.](assets/sticker-base.png)

<!--
- А это база
- FastAPI тоже поддерживается в решениях modern-python, но в этом году FastAPI везде выпилили
- также еще используется redis, S3 и много чего еще, но про них не сегодня
- такой фундамент, дальше покажу, чем это расширяется
-->

---

<!-- _class: package sticker-side -->

# lite-bootstrap

Подключает observability при запуске сервиса.

| Сигнал | Инструмент |
| :--- | :--- |
| Логи | structlog |
| Метрики | Prometheus |
| Трейсинг | OpenTelemetry |
| Ошибки | Sentry |

###### 34 сервиса. Альтернатива microbootstrap

![This is traced.](assets/sticker-traced.png)

<!--
- lite-bootstrap - это по сути переосмысленный microbootstrap, который не заставляет использовать pydantic-settings для конфигурации
- Например, и к Litestar, и к FastStream можно подключить все вот это добро одним конфигом.
- В нашем проекте у нас есть специальная библиотека с общими настройками, которая умеет готовить конфиги для бутстрапа
-->

---

<!-- _class: code-focus focus-5-6 -->

# Логи и трейсы в Litestar

```python
bootstrapper = LitestarBootstrapper(
    LitestarConfig(
        service_name="chats-api",
        application_config=AppConfig(route_handlers=[list_chats]),
        logging_enabled=True,
        opentelemetry_log_traces=True,
    ),
)
app = bootstrapper.bootstrap()
```

<!--
- небольшой пример, как это выглядит
- под капотом генерируется лайфспан, то есть при завершении приложения лайт бустстрап приберется за собой
- Много всяких настроек, поддерживается fastapi, litestar, faststream, fastmcp и можно без фреймворка тоже запустить
- Также есть внутренний пакет, который содержит общие настройки и подготавливает базовые конфигурации для lite-bootstrap
-->

---

<!-- _class: package sticker-side -->

# modern-di

- Один контейнер для Litestar и FastStream
- Связи по аннотациям типов
- Скоупы, как в "дишке"

###### 30 сервисов

![DI много. Моего нет.](assets/sticker-di.png)

<!--
- вначале появился that-depends - так как dependency-injector какое-то время был заброшен и нужна была замена
- потом подсмотрел у дишки скоупы и так появился modern-di
-->

---

<!-- _class: dense code-focus focus-10-11 -->

# Зависимость со скоупом запроса

```python
class ChatRepo: ...

@dataclass
class ChatService:
    chat_repo: ChatRepo
    ...

class Dependencies(Group):
    chat_repo = providers.Factory(ChatRepo, scope=Scope.REQUEST)
    chat_service = providers.Factory(ChatService, scope=Scope.REQUEST)

@get("/chat/status")
async def chat_status(chat_service: NamedDependency[ChatService]) -> dict[str, str]:
    ...

groups = [Dependencies]
plugin = ModernDIPlugin(Container(groups=groups), autowired_groups=groups)
app = Litestar(route_handlers=[chat_status], plugins=[plugin])
```

<!--
- chat_service имеет в зависимостях chat_repo, и эти классы свяжутся автоматически
- скоупов в основном используются два: APP - для зависимостей, которые могут жить, пока живет приложение
- либо зависимости, которые актуальны только в рамках одного запроса или сообщения
- обычно chat_repo зависит от ORM сессии со скоупом REQUEST
- который зависит от engine со скоупом APP
-->

---

<!-- _class: package -->

# httpware

HTTP-клиент поверх `httpx2`

| Экосистема | Инструменты устойчивости |
| :--- | :--- |
| .NET | [Microsoft.Extensions.Http.Resilience / Polly](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) |
| Java | [Resilience4j](https://resilience4j.readme.io/docs/getting-started) |
| Go | [Failsafe-go](https://failsafe-go.dev/http/) |

###### 15 сервисов

<!--
- В Python я собрал эти механизмы в клиенте поверх `httpx2` и добавил декодирование ответов в модель.
На старте клодом проводил исследование у соседних экосистем, чтобы перенять лучший опыт.
Покажу пару случаем, где это пригодится.
-->

---

<!-- _class: code-focus focus-5 -->

# Модель `User` из ответа API

```python
class User(BaseModel):
    id: int
    name: str

user = await client.get("/users/42", response_model=User)
```

###### Pydantic, msgspec или свой декодер

![Я вам не dict.](assets/sticker-decoder.png)

<!--
- Модель указываю прямо в запросе. Клиент выбирает декодер по типу и возвращает готовый объект. Есть готовые декодеры для Pydantic и msgspec, можно написать свой.
-->

---

<!-- _class: code-focus focus-3 -->

# Не больше 10 запросов одновременно

```python
client = AsyncClient(
    base_url="https://api.example.test",
    middleware=[AsyncBulkhead(max_concurrent=10, acquire_timeout=0.2)],
)
```

###### До 200 мс ожидания свободного слота

![Всех люблю. Всех не вывезу.](assets/sticker-bulkhead.png)

<!--
- Внешний API замедлился, и все десять слотов заняты. Следующий вызов ждёт освобождения слота до 200 мс. Если слот так и не освободился, клиент отклоняет вызов с `BulkheadFullError` ещё до отправки.
- Был кейс на проде, когда зависимость сервиса таймаутилась и хэлсчеки не успевали отвечать. Видимо из-за большого количества корутин в очереди. Bulkhead в этом случае должен помочь. CircuitBreaker один не справлялся, потому что до его срабатывания у нас уже копилась куча корутин.
-->

---

<!-- _class: code-focus focus-3 -->

# Три ответа 503 подряд открывают breaker

Пауза 30 секунд, затем пробный запрос.

```python
client = AsyncClient(
    base_url="https://api.example.test",
    middleware=[AsyncCircuitBreaker(failure_threshold=3, reset_timeout=30)],
)
```

![Всё. Я обиделся.](assets/sticker-breaker.png)

<!--
- Используем один клиент для вызовов этого API, чтобы breaker помнил предыдущие ошибки. Пока он открыт, клиент сразу отклоняет вызов с `CircuitOpenError`. Через 30 секунд следующий запрос становится пробным. Если он успешен, вызовы продолжаются как обычно.
-->

---

<!-- _class: sticker-side -->

# Другие middleware для HTTP

| Middleware | Что делает |
| :--- | :--- |
| **Retry** | Повторяет вызовы при временном сбое |
| **Timeout** | Ограничивает общее время вызова |
| **Keyed circuit breaker** | Хранит отдельное состояние для каждого API |

![Я не спамлю. Я ретраю.](assets/sticker-retry.png)

<!--
- Retry увеличивает задержку между повторами. AsyncTimeout ограничивает общее время, включая повторы.
-->

---

<!-- _class: package sticker-side -->

# faststream-outbox

Transactional outbox на PostgreSQL

| В транзакции PostgreSQL | После коммита |
| :--- | :--- |
| Сохраняем изменение и событие | Консьюмер забирает событие |

- При откате событие исчезает вместе с изменением
- Пока не отправлено, не удаляется
- Запись можно запланировать на будущее

###### 9 сервисов. Альтернатива - faststream-sqlbroker, faststream-redis-timers

![Я упал. Письмо — нет.](assets/sticker-outbox.png)

<!--
- faststream-outbox добавляет к FastStream очередь на PostgreSQL. Бизнес-изменение и событие сохраняются в общей транзакции SQLAlchemy.
- идею и стартовую архитектуру скомуниздил из PR к фастстриму, которого я не дождался, а задачи надо было решать
- Релей, то бишь читалку таблицы запускаем в отдельном контейнере.
- При повторной доставке нужен inbox, об этом дальше
-->

---

<!-- _class: dense code-focus focus-11 -->

# Данные и событие в одной транзакции

```python
async def create_message(
    session: AsyncSession, broker: OutboxBroker, message_id: str, chat_id: int,
) -> None:
    async with session.begin():
        await session.execute(
            insert(chat_messages).values(id=message_id, chat_id=chat_id)
        )
        await broker.publish(
            {"message_id": message_id, "chat_id": chat_id},
            queue="chat-message-created",
            session=session,
        )
```

<!--
- `publish()` добавляет событие в outbox через ту же сессию.
- При коммите сохраняются обе записи, и консьюмер может забрать событие. При откате отменяются обе записи.
- Доставка at-least-once. Дедупликацию разберём на следующем слайде.
- также если вы вдруг используете транзакции в редисе, то попробуйте faststream-redis-timers
- это почти то же самое, но для редиса
-->

---

<!-- _class: package sticker-side -->

# sqlalchemy-inbox

Transactional inbox на PostgreSQL

| Что произошло | Что делает обработчик |
| :--- | :--- |
| Первая доставка | Сохраняет отметку и меняет данные в одной транзакции |
| Дубль | Находит отметку и пропускает повтор |
| Сбой до коммита | Откатывает отметку. Повтор можно обработать |

###### 6 сервисов

![Тебя уже кормили.](assets/sticker-inbox.png)



---

<!-- _class: code-focus focus-4-5 -->

# Как пропустить повторное сообщение

```python
async def on_message(session: AsyncSession, message_id: str, chat_id: int) -> None:
    async with session.begin():
        inbox = Inbox(session, inbox_table)
        if not await inbox.claim(scope="update-unread", message_id=message_id):
            return
        await update_unread(session, chat_id)
```

<!--
- При выходе из `session.begin()` отметка и изменение счётчика коммитятся вместе. Если запись завершится ошибкой, транзакция откатит и отметку, и изменение.
- inbox_table уже создана миграцией, message_id сохраняется при повторной доставке.
-->

---

<!-- _class: package sticker-side -->

# faststream-concurrent-aiokafka

Обработчики работают параллельно, смещение коммитится по порядку.

| Offset в одной партиции | Состояние | Что с коммитом |
| :--- | :--- | :--- |
| **40** | Ещё обрабатывается | Ждём |
| **41** | Обработка завершилась | Ждём 40 |

###### 8 сервисов

![Кто быстро работает, тот ждёт.](assets/sticker-kafka.png)

<!--
- Один обработчик ждёт ответа от базы. Пока он ждёт, можно заняться следующим сообщением. Обработчики могут завершаться в разном порядке, поэтому смещение в Kafka продвигаем только до первого незавершённого сообщения. Когда 40 закончится, можно закоммитить сразу оба.
- Middleware для FastStream с aiokafka. Параллелизм ограничивается, смещения коммитятся пачками по каждой партиции.
-->

---

<!-- _class: sticker-side -->

# Шаблоны сервисов

- **FastAPI** [fastapi-sqlalchemy-template](https://github.com/modern-python/fastapi-sqlalchemy-template)
- **Litestar** [litestar-sqlalchemy-template](https://github.com/modern-python/litestar-sqlalchemy-template)

В обоих уже настроены PostgreSQL, SQLAlchemy, Alembic и pytest. DI через `modern-di`, наблюдаемость через `lite-bootstrap`.

![Скопировал. Теперь архитектор.](assets/sticker-templates.png)

<!--
- С FastAPI-шаблона у меня начался Modern Python. Вернее тогда это был просто личный репозиторий
- Под лайтстар шаблон появился еще когда он был старлайтом
- В обоих шаблонах используется modern-di и lite-bootstrap.
- остальные инструменты в шаблонах пока не используются. В планах собрать близкое к реальному приложение для демонстрации остальных пакетов
-->

---

<!-- _class: closing -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Попробуйте один инструмент из доклада

Если что-то не заработает или будет непонятно, как подключить, напишите мне.

**Артур Шириев**

- Telegram [@lesnik512](https://t.me/lesnik512)
- GitHub [lesnik512](https://github.com/lesnik512)
- Все проекты и шаблоны [modern-python.org](https://modern-python.org/)

![Ну хоть в dev.](assets/sticker-dev.png)

<!--
- Если вы писали что-то похожее, предлагаю обсудить на афтерпати.
-->
