### Pizzas scrolling

Measure scrolling before optimizations 

Average time to generate last 10 frames: 64.88379999991594ms
main.js:494Average time to generate last 10 frames: 59.52030000025843ms
main.js:494Average time to generate last 10 frames: 58.21640000012849ms
main.js:494Average time to generate last 10 frames: 58.233499999914784ms
main.js:494Average time to generate last 10 frames: 60.4365000001053ms
main.js:494Average time to generate last 10 frames: 57.61380000003555ms
main.js:494Average time to generate last 10 frames: 56.920699999864155ms
main.js:494Average time to generate last 10 frames: 59.88310000011552ms


This is the part of the code that should be optimized : 

  var items = document.querySelectorAll('.mover');
  for (var i = 0; i < items.length; i++) {
    var phase = Math.sin((document.body.scrollTop / 1250) + (i % 5));
    items[i].style.left = items[i].basicLeft + 100 * phase + 'px';
  }

We only have to set scrollTop before the loop, as we can see in the previous screenshot there is no more mouse event (yellow bar)!

  var items = document.querySelectorAll('.mover');
  var scrollTop = document.body.scrollTop;
  for (var i = 0; i < items.length; i++) {
    var phase = Math.sin((scrollTop / 1250) + (i % 5));
    items[i].style.left = items[i].basicLeft + 100 * phase + 'px';
  }



Average time to generate last 10 frames: 0.9753999998793006ms
main.js:1Average time to generate last 10 frames: 0.9069000001560198ms
main.js:1Average time to generate last 10 frames: 0.9097999994963175ms
main.js:1Average time to generate last 10 frames: 0.934600000071805ms
main.js:1Average time to generate last 10 frames: 1.1088999997853535ms
main.js:1Average time to generate last 10 frames: 0.9345000002271263ms
main.js:1Average time to generate last 10 frames: 0.997499999718275ms
main.js:1Average time to generate last 10 frames: 0.9196999997657258ms

time is less than 5mns!

### Pizzas resizing

Measure resize before optimizations



Time to resize pizzas: 140.95199999974284ms

This is the part of the code that should be optimized : 

  // Iterates through pizza elements on the page and changes their widths
  function changePizzaSizes(size) {
    for (var i = 0; i < document.querySelectorAll(".randomPizzaContainer").length; i++) {
      var dx = determineDx(document.querySelectorAll(".randomPizzaContainer")[i], size);
      var newwidth = (document.querySelectorAll(".randomPizzaContainer")[i].offsetWidth + dx) + 'px';
      document.querySelectorAll(".randomPizzaContainer")[i].style.width = newwidth;
    }
  }

We only have to calculate the newWith one time because all the pizzas have the same size and with can set a variable with all randomPizzaContainers : 

  // Iterates through pizza elements on the page and changes their widths
  function changePizzaSizes(size) {
    var randomPizzaContainers = document.querySelectorAll(".randomPizzaContainer");
    var dx = determineDx(randomPizzaContainers[0], size);
    var newwidth = (randomPizzaContainers[0].offsetWidth + dx) + 'px';

    for (var i = 0; i < randomPizzaContainers.length; i++) {
      document.querySelectorAll(".randomPizzaContainer")[i].style.width = newwidth;
    }
  }

As we can see with in the previous screenshot, javascript (purple) is lower and the time to resize the pizzas is also lower!



Time to resize pizzas: 3.3810000004450558ms

I can’t explain why I’m still having 30 fps.. but time is less than 5mns!