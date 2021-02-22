## Expanding a text/image when clicking a link
This function returns a html-text with a link that, when clicked, toggles visibility of a div-section containing descriptive text.  
This is done by toggling the hidden-attribute of the div.  
`window.gm.printItem= function( id,descr){`   
`var elmt ="<a0 id='${id}' onclick='(function($event){document.querySelector(\"div#${id}\").toggleAttribute(\"hidden\");})(this);'>${id}</a>";`  
    `elmt +="</br><div hidden id='${id}'>${descr}</div>";`  
`return(elmt);`  
`};`  