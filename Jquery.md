> #tip : active and inactive : add or remove css
```js
$("#scroll-link").click(function () {
	   $(this).addClass("highlight").siblings().removeClass("highlight");
});
```