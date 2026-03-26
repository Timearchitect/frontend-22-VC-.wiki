Erica - firebase komihåg user

Elin - css feature

# FE25:

## Mohammed
* [Mohammed](https://github.com/mohammed-alpha91) (sanitize script taggs and autoplay)
[pullrequest](https://github.com/Timearchitect/frontend-22-VC-/pull/56)
```js

function sanitizeHtml(input) {
  const temp = document.createElement("div");
  temp.innerHTML = input;

  temp.querySelectorAll("script").forEach(el => el.remove());

  // Ta bort farliga attribut + autoplay
  temp.querySelectorAll("*").forEach(el => {
    [...el.attributes].forEach(attr => {
      const name = attr.name.toLowerCase();

      if (name.startsWith("on") || name === "autoplay") {
        el.removeAttribute(attr.name);
      }
    });
  });

  return temp.innerHTML;
}

```

När man skickar in audio/videoplayer så tar den bort autoplay.

![feature på anti autoplay](https://github.com/Timearchitect/frontend-22-VC-/blob/main/docs/mohammed%20anti%20autoplay.gif)
---
* [Mohammed](https://github.com/mohammed-alpha91) (pop sound on delete message)[pullrequest](https://github.com/Timearchitect/frontend-22-VC-/pull/61)

Pop sound on delete messages:
[audiofile](https://github.com/Timearchitect/frontend-22-VC-/blob/main/docs/pop.mp3)

```js

const deleteSound = new Audio("./pop.mp3");

  if (confirm("Delete message?")) {

       deleteSound.currentTime = 0; 
       deleteSound.play().catch(err => console.log(err));

       bubble.remove();
       remove(ref(db, bubble.id));
  }
```
---
## David

* David [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

* David [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

---
## Bianca

* Bianca [Pullrequest #64](https://github.com/Timearchitect/frontend-22-VC-/pull/64)


