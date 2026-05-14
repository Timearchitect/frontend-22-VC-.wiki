Erica - firebase komihåg user

Elin - css feature

# FE25:

## Mohammed A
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
* [Mohammed](https://github.com/mohammed-alpha91) (pop sound on delete message) [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/61)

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
## David B

* [David](https://github.com/Davve420) [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

Effect på meddelande när man skapar den:

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/3eb3c53c-a521-4bf1-ac28-435b8d8360a8"/>


+ CSS på headern:

<img width="1700" height="60" alt="image" src="https://github.com/user-attachments/assets/fb4e9144-bbb2-432f-9a77-0cd300ff472b" />
**vs**
<img width="1700" height="60" alt="image" src="https://github.com/user-attachments/assets/40114524-3344-496d-916d-6a9d474c1d21" />



* [David](https://github.com/Davve420) [Pullrequest #61](https://github.com/Timearchitect/frontend-22-VC-/pull/63)

Converted the emoji textfield into a modal for messaging. Removed the message promt. 

![modal](https://github.com/user-attachments/assets/68883191-0f8e-413a-ac61-84d20d5d52ad)


---
## Bianca A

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

---
## Daniel

* [Daniel](https://github.com/adlounid) [Pullrequest #66](https://github.com/Timearchitect/frontend-22-VC-/pull/66) 

Google translate:

<img width="424" height="116" alt="image" src="https://github.com/user-attachments/assets/55fa74cc-ac06-4cca-a440-05e0a6b8e841" />

rad 145:

```html
<script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({
    pageLanguage: 'sv', 
    layout: google.translate.TranslateElement.InlineLayout.SIMPLE
  }, 'google_translate_element');
}
</script>

<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```

---
## Elin K

* [Elin](https://github.com/ElinmK/) [Pullrequest #67](https://github.com/Timearchitect/frontend-22-VC-/pull/67)

Text limit 

![limit](https://github.com/user-attachments/assets/5bed46ed-8167-408c-ac6a-370eb9baa1ad)


---

## Jenny H

* [Jenny](https://github.com/jenhangso)  [Pullrequest #69](https://github.com/Timearchitect/frontend-22-VC-/pull/69)

Edit message function with pen icon

![edit text](https://github.com/user-attachments/assets/f1c04cb1-74cf-425b-9642-92b9980cef5d)

---

## Anwer S

* [Anwer](https://github.com/Anwer148) [Pullrequest #70](https://github.com/Timearchitect/frontend-22-VC-/pull/70)

```js
/**
 Automatisk rensning efter 5 minuter
 */
function cleanupOldMessages() {
  const secondsToLive = 600; 
  const expirationMs = secondsToLive * 1000;
  const now = Date.now();

  get(ref(db, "/")).then((snapshot) => {
    if (snapshot.exists()) {
      snapshot.forEach((childSnapshot) => {
        const data = childSnapshot.val();
        const key = childSnapshot.key;

        if (key === "settings") return;

        const createdAt = new Date(data.dateOfCretion).getTime();

        if (!isNaN(createdAt) && (now - createdAt) > expirationMs) {
          console.log(`Rensar meddelande efter 10 minuter: ${key}`);
          remove(ref(db, `/${key}`));
        }
      });
    }
  }).catch((err) => console.error("Rensningsfel:", err));
}

cleanupOldMessages();

setInterval(cleanupOldMessages, 60000); // check varje minut
```

## Abdel https://github.com/abdelsalem-max
