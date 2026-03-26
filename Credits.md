Erica - firebase komihåg user

Elin - css feature

# FE25:

## Mohammed
* [Mohammed](https://github.com/mohammed-alpha91) (sanitize script taggs and autoplay)
[ Pullrequest #56](https://github.com/Timearchitect/frontend-22-VC-/pull/56)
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
* [Mohammed](https://github.com/mohammed-alpha91) (pop sound on delete message)[pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/61)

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

* [David](https://github.com/Davve420) [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

* [David](https://github.com/Davve420) [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

---
## Bianca

* [Bianca](https://github.com/Ladybianca) [Pullrequest #64](https://github.com/Timearchitect/frontend-22-VC-/pull/64)

Man kan välja bakgrundsfärg på headern åt vänser & den ändras live för alla, den sätter in färgkoden i firebase.
I json under **settings -> background**.
i [docs/script.js](https://github.com/Timearchitect/frontend-22-VC-/blob/main/docs/script.js) rad 575:

```js
function saveBackground(color) {
  set(ref(db,'settings/background'),color);
}

function loadBackground(){
  get(ref(db,'settings/background')).then(snapshot =>{
    if(snapshot.exists()){
      const color = snapshot.val();
      document.body.style.background = snapshot.val();
      colorPicker.value = color;
    }
  });
}

const colorPicker = document.querySelector('#colorPicker');

colorPicker.addEventListener('input',(e)=>{
  const color = e.target.value;
  document.body.style.background = color;
  saveBackground(color);
});

window.onload = ()=> {
  loadBackground();
}
```
<img width="768" height="289" alt="image" src="https://github.com/user-attachments/assets/f2fbfc6e-7257-4066-8493-1f403572d7e2" />

![färgtema](https://github.com/user-attachments/assets/6217eb07-32d5-48b6-ab8b-482375ff74ee)

