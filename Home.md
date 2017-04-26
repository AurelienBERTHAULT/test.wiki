# Commencer par créer une extension "HelloWorld"

Créer un dossier vide ```extension``` sur le bureau

Le glisser-déposer dans la page chrome://extensions

**CONSTATER**

Ouvrir le nouveau dossier dans sublime

Créer un fichier manifest.json

Y copier les trois lignes obligatoires : 
```json
{
   "manifest_version": 2,
   "name": "My Extension",
   "version": "1.0.0",
}
```

**CONSTATER**

Définir une browser_action avec : "default_popup": "popup.html" : 
```json
    "browser_action":
    {
	"default_title": "Mon extension",
	"default_popup": "popup.html"
    }
```

Créer la page popup.html avec un texte Hello world : 
```html
    <html>
	<head></head>
	
	<body>
	    <button id="disableLinksButton">Disable links</button>
	</body>
    </html>
```

**CONSTATER**

# Au clic sur un bouton, les balises ```<a href=””>``` dans une page de résultats deviennent inactives

Supprimer le texte hello world!

Ajouter le bouton avec l’id :
```html
<button id="disableLinksButton">Disable links</button>
``` 

Ajouter l’inclusion du popup.js : 
```html
<script src="popup.js"></script>
``` 

Créer le popup.js

Ajout l’event listener sur le bouton : 
```javascript
document.getElementById("disableLinksButton").addEventListener("click", function(){
    //TODO
});
```

Créer un fichier “background.js”

Ajouter sa déclaration dans le manifeste : 
```json
    "background": {
	"scripts": ["background.js"]
    },
```

Compléter le popup.js (à la place du "//TODO") : 
```javascript
chrome.extension.getBackgroundPage().handleButtonClick();
```

Ajouter la fonction handleButtonClick() dans le fichier ```background.js``` : 
```javascript
function handleButtonClick(){
    chrome.tabs.executeScript(null, {file:"disableLink.js", runAt:"document_end"})
}	
```

Créer le fichier disablelink : 
```javascript
﻿var anchors = document.getElementsByTagName("a");

for (var i = 0; i < anchors.length; i++) {
    anchors[i].href = "javascript:void(0);";
}
```

**CONSTATER** le **FAIL**

Mettre les bonnes permissions : 
```json
    "permissions":[
	"tabs",
	"*://*/*"
    ],
```

**CONSTATER** le **SUCCESS**

# L’extension affiche le nombre de liens désactivés cette fois-ci

Ajouter la fin du disablelink : 
```javascript
var message = anchors.length + ' liens traités';

console.log(message);

chrome.runtime.sendMessage({message: message}, function(response) {
  console.log("L'extension a été notifiée de ce fait");
});
```

Ajouter le message listener dans background : 
```javascript
// Message listener
chrome.runtime.onMessage.addListener(
  function(request, sender, sendResponse) {
	console.log(sender.tab ?
				"from a content script:" + sender.tab.url :
				"from the extension");
				
	if (typeof request.message != "undefined") {
		console.log('Mon content script a fini');
		console.log(request.message + ' sur ' + sender.tab.url);
	}
  }
);
```

**CONSTATER** le **FAIL console.log()** puis le **SUCCESS**

# L’extension affiche également le nombre de liens désactivés les fois précédentes

Ajouter une liste vide au fichier ```popup.html``` : 
```html
<ul id="history">
</ul>
```

Ajouter une variable contenant l'historique dans le fichier ```background.js``` :
```javascript
var myHistory = [];
``` 

Ajouter dans le Message Listener du fichier ```background.js``` : 
```javascript
addToAndBuildHistory(request.message + ' sur ' + sender.tab.url);
``` 

Création de la fonction : 
```javascript
function addToAndBuildHistory(newElement) {
    addToHistory(newElement);
    //TODO Demander à la vue d'afficher l'historique sous la forme d'une liste
}
```

Création de la fonction : 
```javascript
function addToHistory(newElement) {
    myHistory.push(newElement);
    saveHistory();
}
```


Création de la fonction : 
```javascript
function saveHistory(){
    chrome.storage.local.set({'myHistory': myHistory}, function() {
	console.log('Saved!');
    });
}
```

Demande de permission pour le storage dans le manifeste : 
```json
"storage"
```

Créons une fonction pour retrouver facilement une vue : 
```javascript
function getView(viewName){
	var viewTabUrl = chrome.extension.getURL(viewName);
	
	var views = chrome.extension.getViews();
	for (var i = 0; i < views.length; i++) {
		var view = views[i];

		// If this view has the right URL and hasn't been used yet...
		if (view.location.href == viewTabUrl) {

			return view;
		}
	}
}
```

Demandons à la vue d'afficher l'historique sous la forme d'une liste : 
```javascript
getView('popup.html').buildHistory(myHistory);
```

Création de la fonction dans le fichier ```popup.js``` : 
```javascript
function buildHistory(myHistory) {
	document.getElementById("history").innerHTML = '';
	myHistory.forEach(function(element) {
		var li = document.createElement("li");
		li.appendChild(document.createTextNode(element));
		document.getElementById("history").appendChild(li);
	});
}
```

**CONSTATER** le fail du retrieve à l'ouverture de l'extension

Lancer la récupération de l'historique depuis le storage : 
```javascript
window.onload = function() {
	chrome.extension.getBackgroundPage().retrieveHistoryFromStorage();
}
```

Ajouter la nouvelle fonction dans le fichier ```background.js``` : 
```javascript
function retrieveHistoryFromStorage(){
	chrome.storage.local.get('myHistory', function (result) {
		console.log('results' + JSON.stringify(result))
		myHistory = Array.from(result.myHistory);
		console.log(myHistory);
		getView('popup.html').buildHistory(myHistory);
	});
}
``` 

**CONSTATER**

# Une page d’options permet de réinitialiser l’affichage de l’historique 

Déclaration de la page d'option dans le manifeste : 
```json
"options_page": "options.html",
```

Création de la nouvelle page ```options.html``` : 
```html
<html>
	<head>
		<script src="option.js"></script>
	</head>
	
	<body>
		<h1>Mes options</h1>
		
		<button id="reset">RESET HISTORY</button>
	</body>
</html>
```

Création du nouveau fichier ```options.js``` : 
```javascript
document.addEventListener('DOMContentLoaded', function() {
    document.getElementById('reset').addEventListener('click', function(){
        chrome.extension.getBackgroundPage().handleResetHistory();
    });
})
```

Création de la nouvelle fonction dans le fichier ```background.js``` : 
```javascript
function handleResetHistory(){
	myHistory = [];
	saveHistory();
	getView('popup.html').resetHistory();
}
```

Création de la nouvelle fonction dans le fichier ```popup.js``` : 
```javascript
function resetHistory(){
	document.getElementById("history").innerHTML = '';
}
```

**CONSTATER**