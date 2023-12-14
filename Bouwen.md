## Building ⚒️ 

De user story 

Live Link : [Website](https://jason2426.github.io/fix-the-flow-interactive-website/)

De code dus tot zover

``` html 
HTML 

   <section class="layout">
            <button id="first">NO POVERTY</button>
            <button id="second">ZERO HUNGER</button>
            <button id="third">GOOD HEALTH AND WELL BEING</button>
   </section>

```

```css 
CSS 

.changeSize {
    width: 28em;
    height: 14em;
    transition: all 0.4s ease-in-out;
  
}
.changeBack {
    width: 7em;
    height: 7em;
}

```

``` js 
Javascript

 let first = document.querySelector('#first')

first.addEventListener('click', function(){

  first.classList.add('changeSize');
})

```

### Bronnen 🍵 

Hieronder een aantal bronnen die ik heb gebruikt tijdens het bouwen van de Micro interactie

* [UI Events](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events)

* [Javascript Variables](https://javascript.info/variables)

* [CSS Transition voor een smooth animation ](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)
