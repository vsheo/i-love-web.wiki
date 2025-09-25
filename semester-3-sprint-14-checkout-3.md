# 25/09/2025

github rest api workshop met jad

[codepen](https://codepen.io/vrsh/pen/bNEVMww?editors=0011)

## wiki fetch
de URL om een specifieke wiki op te halen `https://raw.githubusercontent.com/wiki/vsheo/i-love-web/Home.md`

met een fetch:
```JS
fetch('https://raw.githubusercontent.com/wiki/vsheo/i-love-web/Home.md')
    .then(resp => resp.text())
    .then(text => console.log(text))
```