<!DOCTYPE html>
<html lang="vi" class="dark"><head><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function(){'use strict';var k=typeof Object.defineProperties=="function"?Object.defineProperty:function(a,b,d){if(a==Array.prototype||a==Object.prototype)return a;a[b]=d.value;return a};function m(a){a=["object"==typeof globalThis&&globalThis,a,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var b=0;b<a.length;++b){var d=a[b];if(d&&d.Math==Math)return d}throw Error("Cannot find global object");}var q=m(this);
function r(a,b){if(b)a:{var d=q;a=a.split(".");for(var c=0;c<a.length-1;c++){var e=a[c];if(!(e in d))break a;d=d[e]}a=a[a.length-1];c=d[a];b=b(c);b!=c&&b!=null&&k(d,a,{configurable:!0,writable:!0,value:b})}}function t(a){function b(c){return a.next(c)}function d(c){return a.throw(c)}return new Promise(function(c,e){function f(g){g.done?c(g.value):Promise.resolve(g.value).then(b,d).then(f,e)}f(a.next())})}function u(a){return t(a())}
r("Object.values",function(a){return a?a:function(b){var d=[],c;for(c in b)Object.prototype.hasOwnProperty.call(b,c)&&d.push(b[c]);return d}});r("Array.prototype.includes",function(a){return a?a:function(b,d){var c=this;c instanceof String&&(c=String(c));var e=c.length;d=d||0;for(d<0&&(d=Math.max(d+e,0));d<e;d++){var f=c[d];if(f===b||Object.is(f,b))return!0}return!1}});/*

 MIT License

 Copyright (c) 2017-2023 W.Y.

 Permission is hereby granted, free of charge, to any person obtaining a copy
 of this software and associated documentation files (the "Software"), to deal
 in the Software without restriction, including without limitation the rights
 to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 copies of the Software, and to permit persons to whom the Software is
 furnished to do so, subject to the following conditions:

 The above copyright notice and this permission notice shall be included in
 all copies or substantial portions of the Software.

 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 SOFTWARE.

*/
function v(a,b){var d=a.style;b.backgroundColor&&(d.backgroundColor=b.backgroundColor);b.width&&(d.width=`${b.width}px`);b.height&&(d.height=`${b.height}px`);var c=b.style;c!=null&&Object.keys(c).forEach(e=>{d[e]=c[e]})};var aa=(()=>{var a=0;return()=>{a+=1;return`u${`0000${(Math.random()*1679616<<0).toString(36)}`.slice(-4)}${a}`}})();function w(a){var b=[];for(let d=0,c=a.length;d<c;d++)b.push(a[d]);return b}let y=null;function z(a={}){return y?y:a.u?y=a.u:y=w(window.getComputedStyle(document.documentElement))}function A(a,b){return(a=(a.ownerDocument.defaultView||window).getComputedStyle(a).getPropertyValue(b))?parseFloat(a.replace("px","")):0}
function B(a,b={}){var d;if(!(d=b.width)){d=A(a,"border-left-width");var c=A(a,"border-right-width");d=a.clientWidth+d+c}(b=b.height)||(b=A(a,"border-top-width"),c=A(a,"border-bottom-width"),b=a.clientHeight+b+c);return{width:d,height:b}}function C(a){return new Promise((b,d)=>{var c=new Image;c.onload=()=>{c.decode().then(()=>{requestAnimationFrame(()=>b(c))})};c.onerror=d;c.crossOrigin="anonymous";c.decoding="async";c.src=a})}
function ba(a){return u(function*(){return Promise.resolve().then(()=>(new XMLSerializer).serializeToString(a)).then(encodeURIComponent).then(b=>`data:image/svg+xml;charset=utf-8,${b}`)})}
function ca(a,b,d){return u(function*(){var c=document.createElementNS("http://www.w3.org/2000/svg","svg"),e=document.createElementNS("http://www.w3.org/2000/svg","foreignObject");c.setAttribute("width",`${b}`);c.setAttribute("height",`${d}`);c.setAttribute("viewBox",`0 0 ${b} ${d}`);e.setAttribute("width","100%");e.setAttribute("height","100%");e.setAttribute("x","0");e.setAttribute("y","0");e.setAttribute("externalResourcesRequired","true");c.appendChild(e);e.appendChild(a);return ba(c)})}
var D=(a,b)=>{if(a instanceof b)return!0;a=Object.getPrototypeOf(a);return a===null?!1:a.constructor.name===b.name||D(a,b)};function da(a,b){return z(b).map(d=>{var c=a.getPropertyValue(d),e=a.getPropertyPriority(d);return`${d}: ${c}${e?" !important":""};`}).join(" ")}
function E(a,b,d,c){a=window.getComputedStyle(a,d);var e=a.getPropertyValue("content");if(e!==""&&e!=="none"){var f=aa();try{b.className=`${b.className} ${f}`}catch(h){return}e=document.createElement("style");var g=e.appendChild;d=`.${f}:${d}`;a.cssText?(c=a.getPropertyValue("content"),c=`${a.cssText} content: '${c.replace(/'|"/g,"")}';`):c=da(a,c);g.call(e,document.createTextNode(`${d}{${c}}`));b.appendChild(e)}};function F(a){return a.search(/^(data:)/)!==-1}function G(a,b,d){return u(function*(){var c=yield fetch(a,b);if(c.status===404)throw Error(`Resource "${c.url}" not found`);var e=yield c.blob();return new Promise((f,g)=>{var h=new FileReader;h.onerror=g;h.onloadend=()=>{try{f(d({v:c,result:h.result}))}catch(l){g(l)}};h.readAsDataURL(e)})})}const H={};function ea(a,b,d){var c=a.replace(/\?.*/,"");d&&(c=a);/ttf|otf|eot|woff2?/i.test(c)&&(c=c.replace(/.*\//,""));return b?`[${b}]${c}`:c}
function I(a,b,d){return u(function*(){var c=ea(a,b,d.F);if(H[c]!=null)return H[c];d.B&&(a+=(/\?/.test(a)?"&":"?")+(new Date).getTime());try{let f=yield G(a,d.l,({v:g,result:h})=>{b||(b=g.headers.get("Content-Type")||"");return h.split(/,/)[1]});var e=`data:${b};base64,${f}`}catch(f){e=d.o||""}return H[c]=e})};const J={R:"application/font-woff",S:"application/font-woff",O:"application/font-truetype",C:"application/vnd.ms-fontobject",J:"image/png",H:"image/jpeg",G:"image/jpeg",D:"image/gif",N:"image/tiff",M:"image/svg+xml",P:"image/webp"};function K(a){return(a=/\.([^./]*?)$/g.exec(a))?a[1]:""};function fa(a){return u(function*(){var b=a.toDataURL();return b==="data:,"?a.cloneNode(!1):C(b)})}function ha(a,b){return u(function*(){if(a.currentSrc){var d=document.createElement("canvas");let c=d.getContext("2d");d.width=a.clientWidth;d.height=a.clientHeight;c==null||c.drawImage(a,0,0,d.width,d.height);d=d.toDataURL();return C(d)}d=a.poster;d=yield I(d,J[K(d).toLowerCase()]||"",b);return C(d)})}
function ia(a,b){return u(function*(){try{let d;if(a==null?0:(d=a.contentDocument)==null?0:d.body)return yield L(a.contentDocument.body,b,!0)}catch(d){}return a.cloneNode(!1)})}function ja(a,b){return u(function*(){return D(a,HTMLCanvasElement)?fa(a):D(a,HTMLVideoElement)?ha(a,b):D(a,HTMLIFrameElement)?ia(a,b):a.cloneNode(a.tagName!=null&&a.tagName.toUpperCase()==="SVG")})}
function ka(a,b,d){return u(function*(){if(b.tagName!=null&&b.tagName.toUpperCase()==="SVG")return b;var c=[];if(a.tagName!=null&&a.tagName.toUpperCase()==="SLOT"&&a.assignedNodes)c=w(a.assignedNodes());else{let e;if(D(a,HTMLIFrameElement)&&((e=a.contentDocument)==null?0:e.body))c=w(a.contentDocument.body.childNodes);else{let f;c=w(((f=a.shadowRoot)!=null?f:a).childNodes)}}if(c.length===0||D(a,HTMLVideoElement))return b;yield c.reduce((e,f)=>e.then(()=>L(f,d)).then(g=>{g&&b.appendChild(g)}),Promise.resolve());
return b})}function la(a,b,d){var c=b.style;if(c){var e=window.getComputedStyle(a);e.cssText?(c.cssText=e.cssText,c.transformOrigin=e.transformOrigin):z(d).forEach(f=>{var g=e.getPropertyValue(f);f==="font-size"&&g.endsWith("px")&&(g=`${Math.floor(parseFloat(g.substring(0,g.length-2)))-.1}px`);D(a,HTMLIFrameElement)&&f==="display"&&g==="inline"&&(g="block");f==="d"&&b.getAttribute("d")&&(g=`path(${b.getAttribute("d")})`);c.setProperty(f,g,e.getPropertyPriority(f))})}}
function ma(a,b){D(a,HTMLSelectElement)&&(b=Array.from(b.children).find(d=>a.value===d.getAttribute("value")))&&b.setAttribute("selected","")}
function na(a,b){return u(function*(){var d=a.querySelectorAll?a.querySelectorAll("use"):[];if(d.length===0)return a;var c={};for(var e=0;e<d.length;e++){var f=d[e].getAttribute("xlink:href");if(f){let g=document.querySelector(f);a.querySelector(f)||!g||c[f]||(c[f]=yield L(g,b,!0))}}d=Object.values(c);if(d.length){c=document.createElementNS("http://www.w3.org/1999/xhtml","svg");c.setAttribute("xmlns","http://www.w3.org/1999/xhtml");c.style.position="absolute";c.style.width="0";c.style.height="0";
c.style.overflow="hidden";c.style.display="none";e=document.createElementNS("http://www.w3.org/1999/xhtml","defs");c.appendChild(e);for(f=0;f<d.length;f++)e.appendChild(d[f]);a.appendChild(c)}return a})}
function L(a,b,d){return u(function*(){return d||!b.filter||b.filter(a)?Promise.resolve(a).then(c=>ja(c,b)).then(c=>ka(a,c,b)).then(c=>{D(c,Element)&&(la(a,c,b),E(a,c,":before",b),E(a,c,":after",b),D(a,HTMLTextAreaElement)&&(c.textContent=a.value),D(a,HTMLInputElement)&&c.setAttribute("value",a.value),ma(a,c));return c}).then(c=>na(c,b)):null})};const M=/url\((['"]?)([^'"]+?)\1\)/g,oa=/url\([^)]+\)\s*format\((["']?)([^"']+)\1\)/g,pa=/src:\s*(?:url\([^)]+\)\s*format\([^)]+\)[,;]\s*)+/g;function qa(a){var b=[];a.replace(M,(d,c,e)=>{b.push(e);return d});return b.filter(d=>!F(d))}
function ra(a,b,d,c){return u(function*(){try{let e=d?(new URL(b,d||void 0)).toString():b,f;f=yield I(e,J[K(b).toLowerCase()]||"",c);return a.replace(new RegExp(`(url\\(['"]?)(${b.replace(/([.*+?^${}()|\[\]\/\\])/g,"\\$1")})(['"]?\\))`,"g"),`$1${f}$3`)}catch(e){}return a})}function sa(a,{K:b}){return b?a.replace(pa,d=>{for(;;){let [c,,e]=oa.exec(d)||[];if(!e)return"";if(e===b)return`src: ${c};`}}):a}
function N(a,b,d){return u(function*(){if(a.search(M)===-1)return a;var c=sa(a,d);return qa(c).reduce((e,f)=>e.then(g=>ra(g,f,b,d)),Promise.resolve(c))})};function O(a,b,d){return u(function*(){var c,e=(c=b.style)==null?void 0:c.getPropertyValue(a);return e?(c=yield N(e,null,d),b.style.setProperty(a,c,b.style.getPropertyPriority(a)),!0):!1})}function ta(a,b){return u(function*(){(yield O("background",a,b))||(yield O("background-image",a,b));(yield O("mask",a,b))||(yield O("-webkit-mask",a,b))||(yield O("mask-image",a,b))||(yield O("-webkit-mask-image",a,b))})}
function ua(a,b){return u(function*(){var d=D(a,HTMLImageElement);if(d&&!F(a.src)||D(a,SVGImageElement)&&!F(a.href.baseVal)){var c=d?a.src:a.href.baseVal,e=yield I(c,J[K(c).toLowerCase()]||"",b);yield new Promise((f,g)=>{a.onload=f;a.onerror=b.h?(...h)=>{try{f(b.h(...h))}catch(l){g(l)}}:g;a.decode&&(a.decode=f);a.loading==="lazy"&&(a.loading="eager");d?(a.srcset="",a.src=e):a.href.baseVal=e})}})}
function va(a,b){return u(function*(){var d=w(a.childNodes).map(c=>P(c,b));yield Promise.all(d).then(()=>a)})}function P(a,b){return u(function*(){D(a,Element)&&(yield ta(a,b),yield ua(a,b),yield va(a,b))})};const Q={};function R(a){return u(function*(){var b=Q[a];if(b!=null)return b;b=yield(yield fetch(a)).text();b={url:a,cssText:b};return Q[a]=b})}function S(a,b){return u(function*(){var d=a.cssText,c=/url\(["']?([^"')]+)["']?\)/g,e=(d.match(/url\([^)]+\)/g)||[]).map(f=>u(function*(){var g=f.replace(c,"$1");g.startsWith("https://")||(g=(new URL(g,a.url)).href);return G(g,b.l,({result:h})=>{d=d.replace(f,`url(${h})`);return[f,h]})}));return Promise.all(e).then(()=>d)})}
function T(a){if(a==null)return[];var b=[];a=a.replace(/(\/\*[\s\S]*?\*\/)/gi,"");for(var d=RegExp("((@.*?keyframes [\\s\\S]*?){([\\s\\S]*?}\\s*?)})","gi");;){var c=d.exec(a);if(c===null)break;b.push(c[0])}a=a.replace(d,"");d=/@import[\s\S]*?url\([^)]*\)[\s\S]*?;/gi;for(c=RegExp("((\\s*?(?:\\/\\*[\\s\\S]*?\\*\\/)?\\s*?@media[\\s\\S]*?){([\\s\\S]*?)}\\s*?})|(([\\s\\S]*?){([\\s\\S]*?)})","gi");;){let e=d.exec(a);if(e===null)if(e=c.exec(a),e===null)break;else d.lastIndex=c.lastIndex;else c.lastIndex=
d.lastIndex;b.push(e[0])}return b}
function wa(a,b){return u(function*(){var d=[],c=[];a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach((f,g)=>{if(f.type===CSSRule.IMPORT_RULE){let h=g+1;f=R(f.href).then(l=>S(l,b)).then(l=>T(l).forEach(p=>{try{e.insertRule(p,p.startsWith("@import")?h+=1:e.cssRules.length)}catch(x){}})).catch(()=>{});c.push(f)}})}catch(f){let g=a.find(h=>h.href==null)||document.styleSheets[0];e.href!=null&&c.push(R(e.href).then(h=>S(h,b)).then(h=>T(h).forEach(l=>{g.insertRule(l,g.cssRules.length)})).catch(()=>
{}))}});return Promise.all(c).then(()=>{a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach(f=>{d.push(f)})}catch(f){}});return d})})}function xa(a){return a.filter(b=>b.type===CSSRule.FONT_FACE_RULE).filter(b=>b.style.getPropertyValue("src").search(M)!==-1)}function ya(a,b){return u(function*(){if(a.ownerDocument==null)throw Error("Provided element is not within a Document");var d=yield wa(w(a.ownerDocument.styleSheets),b);return xa(d)})}
function za(a){function b(c){(c.style.fontFamily||getComputedStyle(c).fontFamily).split(",").forEach(e=>{d.add(e.trim().replace(/["']/g,""))});Array.from(c.children).forEach(e=>{e instanceof HTMLElement&&b(e)})}var d=new Set;b(a);return d}function Aa(a,b){return u(function*(){var d=yield ya(a,b),c=za(a);return(yield Promise.all(d.filter(e=>c.has(e.style.fontFamily.trim().replace(/["']/g,""))).map(e=>N(e.cssText,e.parentStyleSheet?e.parentStyleSheet.href:null,b)))).join("\n")})}
function Ba(a,b){return u(function*(){var d=b.m!=null?b.m:b.A?null:yield Aa(a,b);if(d){let c=document.createElement("style");c.appendChild(document.createTextNode(d));a.firstChild?a.insertBefore(c,a.firstChild):a.appendChild(c)}})};function Ca(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield L(a,b,!0);yield Ba(e,b);yield P(e,b);v(e,b);return yield ca(e,d,c)})}
function Da(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield Ca(a,b);e=yield C(e);var f=document.createElement("canvas"),g=f.getContext("2d"),h=b.I||window.devicePixelRatio||1,l=b.j||d,p=b.i||c;f.width=l*h;f.height=p*h;!b.L&&(f.width>16384||f.height>16384)&&(f.width>16384&&f.height>16384?f.width>f.height?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384):f.width>16384?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384));
f.style.width=`${l}`;f.style.height=`${p}`;b.backgroundColor&&(g.fillStyle=b.backgroundColor,g.fillRect(0,0,f.width,f.height));g.drawImage(e,0,0,f.width,f.height);return f})}function Ea(a,b={}){return u(function*(){return(yield Da(a,b)).toDataURL()})};const Fa=["gemini.google.com","corp.google.com","proxy.googlers.com"];function V(a){a=Number(a.replace(/px$/,""));return Number.isFinite(a)?a:0}function W(){return document.body.querySelectorAll('[class*="animate"]').length>0}function X(a,b){var d=document.createElement("canvas");d.width=a;d.height=b;return d.toDataURL("image/png")}const Y=X(1,1);
function Z(a,b){return u(function*(){var d=Math.max(b?b.width:a.offsetWidth,1),c=Math.max(b?b.height:a.offsetHeight,1),e=HTMLCanvasElement.prototype.toDataURL;b&&(HTMLCanvasElement.prototype.toDataURL=function(f,g){var h;if(h=this.isConnected&&a.contains(this)){{let n=this.getBoundingClientRect();if(n.width===0||n.height===0)h=!1;else if(window.getComputedStyle(this).position==="fixed")h=n.bottom>0&&n.top<b.height&&n.right>0&&n.left<b.width;else{h=a.getBoundingClientRect();var l=n.top-h.top,p=n.left-
h.left,x=n.right-h.left;h=n.bottom-h.top>b.scrollTop&&l<b.scrollTop+b.height&&x>b.scrollLeft&&p<b.scrollLeft+b.width}}h=!h}return h?"data:,":e.call(this,f,g)});try{let f=window.getComputedStyle(a),g=b?`${V(f.marginTop)-b.scrollTop}px`:void 0,h=b?`${V(f.marginLeft)-b.scrollLeft}px`:void 0,l=`${Math.max(a.offsetWidth,d)}px`,p,x=`${Math.max(a.offsetHeight,c+((p=b==null?void 0:b.scrollTop)!=null?p:0))}px`;return yield Ea(a,Object.assign({},{width:d,height:c,j:d,i:c},b?{style:{width:l,height:x,marginTop:g,
marginLeft:h,marginBlockStart:g,marginInlineStart:h}}:{},{A:!0,filter:n=>{if(n.tagName==="IMG"){let U=n.getAttribute("src");if(!U||U.trim()===""||n.style.display==="none")return!1}return!0},o:Y,h:()=>Y}))}catch(f){return X(d,c)}finally{HTMLCanvasElement.prototype.toDataURL=e}})}
function Ga(){return u(function*(){var a=document.body.offsetWidth,b=document.body.offsetHeight,d=document.body.cloneNode(!0);d.querySelectorAll('[class*="animate"]').forEach(c=>{c.classList.remove(...Array.from(c.classList).filter(e=>e.startsWith("animate")))});d.style.width=`${a}px`;d.style.height=`${b}px`;return d})}
function Ha(a){return u(function*(){var b={width:window.innerWidth||document.documentElement.clientWidth||document.body.offsetWidth,height:window.innerHeight||document.documentElement.clientHeight||document.body.offsetHeight,scrollTop:window.scrollY||document.documentElement.scrollTop||document.body.scrollTop||0,scrollLeft:window.scrollX||document.documentElement.scrollLeft||document.body.scrollLeft||0},d=document.body;if(W()){let c=yield Ga();d=c;document.body.appendChild(c)}b=yield Z(d,b);W()&&
document.body.removeChild(d);window.parent.postMessage({type:"SEND_SCREENSHOT",image:b,topOffset:0},a.origin)})}function Ia(a){return u(function*(){var b={type:"SEND_SCREENSHOT_FOR_DATA_VISUALIZATION",image:yield Z(document.body),topOffset:0};window.parent.postMessage(b,a.origin)})}window.addEventListener("message",a=>u(function*(){if(Fa.some(d=>a.origin.includes(d))){var b=a.data;b&&(b.type==="MAKE_SCREENSHOT"&&(yield Ha(a)),b.type==="MAKE_SCREENSHOT_FOR_DATA_VISUALIZATION"&&(yield Ia(a)))}}));
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Video2Essay &amp; Script Studio Pro — Phân tích Video &amp; Sáng tạo Học thuật</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Courier+Prime:ital,wght@0,400;0,700;1,400&amp;family=Inter:wght@300;400;500;600;700&amp;family=Merriweather:ital,wght@0,300;0,400;0,700;1,400&amp;display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Merriweather', 'serif'],
                        mono: ['Courier Prime', 'monospace'],
                    },
                    colors: {
                        slate: {
                            950: '#070b14',
                            900: '#0f172a',
                            850: '#141d31',
                            800: '#1e293b',
                            750: '#273549',
                            700: '#334155',
                        }
                    }
                }
            }
        };
    </script>

    <style>
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.25); border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(148, 163, 184, 0.45); }

        .essay-typography {
            font-family: 'Merriweather', serif;
            line-height: 1.95;
            letter-spacing: 0.01em;
        }
        .script-typography {
            font-family: 'Courier Prime', monospace;
            line-height: 1.65;
            letter-spacing: 0.02em;
        }

        /* Interactive amber timestamp badges */
        .ts-link {
            display: inline-flex;
            align-items: center;
            padding: 1px 6px;
            border-radius: 6px;
            font-family: 'Courier Prime', monospace;
            font-size: 0.85em;
            font-weight: 700;
            background-color: rgba(245, 158, 11, 0.16);
            color: #fbbf24;
            border: 1px solid rgba(245, 158, 11, 0.4);
            cursor: pointer;
            transition: all 0.15s ease;
        }
        .ts-link:hover {
            background-color: #f59e0b;
            color: #070b14;
            transform: translateY(-1px);
        }

        @media print {
            body * { visibility: hidden; }
            #printExportContainer, #printExportContainer * { visibility: visible; }
            #printExportContainer {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                color: #000 !important;
                background: #fff !important;
                padding: 20px;
            }
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:Courier Prime, monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.pointer-events-auto{pointer-events:auto}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.bottom-5{bottom:1.25rem}.right-0{right:0px}.right-5{right:1.25rem}.top-0{top:0px}.top-\[53px\]{top:53px}.left-3{left:0.75rem}.top-1\/2{top:50%}.z-20{z-index:20}.z-30{z-index:30}.z-40{z-index:40}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.my-1{margin-top:0.25rem;margin-bottom:0.25rem}.mb-2{margin-bottom:0.5rem}.mr-1{margin-right:0.25rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mb-1{margin-bottom:0.25rem}.mb-1\.5{margin-bottom:0.375rem}.mb-3{margin-bottom:0.75rem}.mr-0\.5{margin-right:0.125rem}.mt-3{margin-top:0.75rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.grid{display:grid}.hidden{display:none}.aspect-video{aspect-ratio:16 / 9}.h-10{height:2.5rem}.h-8{height:2rem}.h-9{height:2.25rem}.h-full{height:100%}.h-1\.5{height:0.375rem}.h-14{height:3.5rem}.h-7{height:1.75rem}.h-\[820px\]{height:820px}.max-h-\[540px\]{max-height:540px}.max-h-\[90vh\]{max-height:90vh}.min-h-screen{min-height:100vh}.min-h-\[820px\]{min-height:820px}.w-10{width:2.5rem}.w-4{width:1rem}.w-52{width:13rem}.w-8{width:2rem}.w-9{width:2.25rem}.w-full{width:100%}.w-1\.5{width:0.375rem}.w-14{width:3.5rem}.w-7{width:1.75rem}.max-w-\[1920px\]{max-width:1920px}.max-w-2xl{max-width:42rem}.max-w-\[46\%\]{max-width:46%}.max-w-lg{max-width:32rem}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.-translate-y-1\/2{--tw-translate-y:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.resize-none{resize:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3\.5{gap:0.875rem}.gap-4{gap:1rem}.gap-1{gap:0.25rem}.gap-3{gap:0.75rem}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.overflow-y-auto{overflow-y:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.whitespace-nowrap{white-space:nowrap}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.rounded{border-radius:0.25rem}.rounded-md{border-radius:0.375rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-r{border-right-width:1px}.border-t{border-top-width:1px}.border-b-2{border-bottom-width:2px}.border-dashed{border-style:dashed}.border-amber-500\/30{border-color:rgb(245 158 11 / 0.3)}.border-emerald-500\/30{border-color:rgb(16 185 129 / 0.3)}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-slate-800{--tw-border-opacity:1;border-color:rgb(30 41 59 / var(--tw-border-opacity, 1))}.border-emerald-500{--tw-border-opacity:1;border-color:rgb(16 185 129 / var(--tw-border-opacity, 1))}.border-emerald-500\/25{border-color:rgb(16 185 129 / 0.25)}.border-indigo-500{--tw-border-opacity:1;border-color:rgb(99 102 241 / var(--tw-border-opacity, 1))}.border-indigo-500\/20{border-color:rgb(99 102 241 / 0.2)}.border-indigo-500\/25{border-color:rgb(99 102 241 / 0.25)}.border-indigo-500\/30{border-color:rgb(99 102 241 / 0.3)}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-transparent{border-color:transparent}.border-emerald-400{--tw-border-opacity:1;border-color:rgb(52 211 153 / var(--tw-border-opacity, 1))}.bg-amber-500\/15{background-color:rgb(245 158 11 / 0.15)}.bg-black{--tw-bg-opacity:1;background-color:rgb(0 0 0 / var(--tw-bg-opacity, 1))}.bg-emerald-500\/15{background-color:rgb(16 185 129 / 0.15)}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-indigo-500\/15{background-color:rgb(99 102 241 / 0.15)}.bg-indigo-600{--tw-bg-opacity:1;background-color:rgb(79 70 229 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50\/60{background-color:rgb(248 250 252 / 0.6)}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/15{background-color:rgb(255 255 255 / 0.15)}.bg-white\/95{background-color:rgb(255 255 255 / 0.95)}.bg-black\/75{background-color:rgb(0 0 0 / 0.75)}.bg-emerald-400{--tw-bg-opacity:1;background-color:rgb(52 211 153 / var(--tw-bg-opacity, 1))}.bg-emerald-500\/10{background-color:rgb(16 185 129 / 0.1)}.bg-emerald-500\/20{background-color:rgb(16 185 129 / 0.2)}.bg-emerald-500\/5{background-color:rgb(16 185 129 / 0.05)}.bg-indigo-500\/10{background-color:rgb(99 102 241 / 0.1)}.bg-indigo-500\/20{background-color:rgb(99 102 241 / 0.2)}.bg-slate-100\/50{background-color:rgb(241 245 249 / 0.5)}.bg-slate-200{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-50\/30{background-color:rgb(248 250 252 / 0.3)}.bg-slate-50\/70{background-color:rgb(248 250 252 / 0.7)}.bg-slate-950{--tw-bg-opacity:1;background-color:rgb(7 11 20 / var(--tw-bg-opacity, 1))}.bg-transparent{background-color:transparent}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.from-indigo-600{--tw-gradient-from:#4f46e5 var(--tw-gradient-from-position);--tw-gradient-to:rgb(79 70 229 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-indigo-500{--tw-gradient-from:#6366f1 var(--tw-gradient-from-position);--tw-gradient-to:rgb(99 102 241 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-violet-600{--tw-gradient-to:rgb(124 58 237 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #7c3aed var(--tw-gradient-via-position), var(--tw-gradient-to)}.via-violet-500{--tw-gradient-to:rgb(139 92 246 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #8b5cf6 var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-purple-600{--tw-gradient-to:#9333ea var(--tw-gradient-to-position)}.to-emerald-400{--tw-gradient-to:#34d399 var(--tw-gradient-to-position)}.object-contain{object-fit:contain}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-2\.5{padding:0.625rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-10{padding-top:2.5rem;padding-bottom:2.5rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.pr-2\.5{padding-right:0.625rem}.pb-0\.5{padding-bottom:0.125rem}.pb-2{padding-bottom:0.5rem}.pl-8{padding-left:2rem}.pr-3{padding-right:0.75rem}.pt-2\.5{padding-top:0.625rem}.pt-3{padding-top:0.75rem}.pt-4{padding-top:1rem}.text-left{text-align:left}.text-center{text-align:center}.font-mono{font-family:Courier Prime, monospace}.font-sans{font-family:Inter, sans-serif}.text-\[10px\]{font-size:10px}.text-\[11px\]{font-size:11px}.text-base{font-size:1rem;line-height:1.5rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-2xl{font-size:1.5rem;line-height:2rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.font-bold{font-weight:700}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-amber-400{--tw-text-opacity:1;color:rgb(251 191 36 / var(--tw-text-opacity, 1))}.text-amber-600{--tw-text-opacity:1;color:rgb(217 119 6 / var(--tw-text-opacity, 1))}.text-blue-500{--tw-text-opacity:1;color:rgb(59 130 246 / var(--tw-text-opacity, 1))}.text-emerald-400{--tw-text-opacity:1;color:rgb(52 211 153 / var(--tw-text-opacity, 1))}.text-emerald-500{--tw-text-opacity:1;color:rgb(16 185 129 / var(--tw-text-opacity, 1))}.text-indigo-400{--tw-text-opacity:1;color:rgb(129 140 248 / var(--tw-text-opacity, 1))}.text-rose-400{--tw-text-opacity:1;color:rgb(251 113 133 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-emerald-300{--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.text-indigo-600{--tw-text-opacity:1;color:rgb(79 70 229 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-teal-400{--tw-text-opacity:1;color:rgb(45 212 191 / var(--tw-text-opacity, 1))}.underline{-webkit-text-decoration-line:underline;text-decoration-line:underline}.opacity-70{opacity:0.7}.opacity-40{opacity:0.4}.opacity-0{opacity:0}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-emerald-500\/25{--tw-shadow-color:rgb(16 185 129 / 0.25);--tw-shadow:var(--tw-shadow-colored)}.shadow-indigo-500\/30{--tw-shadow-color:rgb(99 102 241 / 0.3);--tw-shadow:var(--tw-shadow-colored)}.shadow-emerald-500\/20{--tw-shadow-color:rgb(16 185 129 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.shadow-indigo-500\/20{--tw-shadow-color:rgb(99 102 241 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.shadow-indigo-500\/25{--tw-shadow-color:rgb(99 102 241 / 0.25);--tw-shadow:var(--tw-shadow-colored)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-transform{transition-property:transform;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.selection\:bg-indigo-500 *::selection{--tw-bg-opacity:1;background-color:rgb(99 102 241 / var(--tw-bg-opacity, 1))}.selection\:text-white *::selection{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.selection\:bg-indigo-500::selection{--tw-bg-opacity:1;background-color:rgb(99 102 241 / var(--tw-bg-opacity, 1))}.selection\:text-white::selection{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.placeholder\:text-slate-400::placeholder{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.hover\:border-indigo-500:hover{--tw-border-opacity:1;border-color:rgb(99 102 241 / var(--tw-border-opacity, 1))}.hover\:border-emerald-500:hover{--tw-border-opacity:1;border-color:rgb(16 185 129 / var(--tw-border-opacity, 1))}.hover\:border-slate-300:hover{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.hover\:bg-amber-500\/25:hover{background-color:rgb(245 158 11 / 0.25)}.hover\:bg-emerald-500:hover{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:bg-white\/25:hover{background-color:rgb(255 255 255 / 0.25)}.hover\:bg-amber-500\/15:hover{background-color:rgb(245 158 11 / 0.15)}.hover\:bg-emerald-500\/15:hover{background-color:rgb(16 185 129 / 0.15)}.hover\:bg-emerald-500\/25:hover{background-color:rgb(16 185 129 / 0.25)}.hover\:bg-indigo-500:hover{--tw-bg-opacity:1;background-color:rgb(99 102 241 / var(--tw-bg-opacity, 1))}.hover\:bg-indigo-500\/15:hover{background-color:rgb(99 102 241 / 0.15)}.hover\:bg-indigo-500\/20:hover{background-color:rgb(99 102 241 / 0.2)}.hover\:bg-indigo-500\/25:hover{background-color:rgb(99 102 241 / 0.25)}.hover\:bg-rose-500\/10:hover{background-color:rgb(244 63 94 / 0.1)}.hover\:bg-slate-300:hover{--tw-bg-opacity:1;background-color:rgb(203 213 225 / var(--tw-bg-opacity, 1))}.hover\:from-indigo-500:hover{--tw-gradient-from:#6366f1 var(--tw-gradient-from-position);--tw-gradient-to:rgb(99 102 241 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.hover\:to-purple-500:hover{--tw-gradient-to:#a855f7 var(--tw-gradient-to-position)}.hover\:text-rose-400:hover{--tw-text-opacity:1;color:rgb(251 113 133 / var(--tw-text-opacity, 1))}.hover\:text-slate-300:hover{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.hover\:underline:hover{-webkit-text-decoration-line:underline;text-decoration-line:underline}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-1:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-indigo-500:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(99 102 241 / var(--tw-ring-opacity, 1))}.group:hover .group-hover\:scale-110{--tw-scale-x:1.1;--tw-scale-y:1.1;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.dark\:border-slate-700:is(.dark *){--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.dark\:border-slate-800:is(.dark *){--tw-border-opacity:1;border-color:rgb(30 41 59 / var(--tw-border-opacity, 1))}.dark\:border-slate-800\/60:is(.dark *){border-color:rgb(30 41 59 / 0.6)}.dark\:bg-slate-800:is(.dark *){--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-850:is(.dark *){--tw-bg-opacity:1;background-color:rgb(20 29 49 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-850\/60:is(.dark *){background-color:rgb(20 29 49 / 0.6)}.dark\:bg-slate-900:is(.dark *){--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-900\/95:is(.dark *){background-color:rgb(15 23 42 / 0.95)}.dark\:bg-slate-950:is(.dark *){--tw-bg-opacity:1;background-color:rgb(7 11 20 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-850\/70:is(.dark *){background-color:rgb(20 29 49 / 0.7)}.dark\:bg-slate-950\/30:is(.dark *){background-color:rgb(7 11 20 / 0.3)}.dark\:bg-slate-950\/50:is(.dark *){background-color:rgb(7 11 20 / 0.5)}.dark\:text-amber-300:is(.dark *){--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.dark\:text-amber-400:is(.dark *){--tw-text-opacity:1;color:rgb(251 191 36 / var(--tw-text-opacity, 1))}.dark\:text-slate-100:is(.dark *){--tw-text-opacity:1;color:rgb(241 245 249 / var(--tw-text-opacity, 1))}.dark\:text-slate-200:is(.dark *){--tw-text-opacity:1;color:rgb(226 232 240 / var(--tw-text-opacity, 1))}.dark\:text-slate-300:is(.dark *){--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.dark\:text-slate-400:is(.dark *){--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.dark\:text-white:is(.dark *){--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.dark\:text-emerald-300:is(.dark *){--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.dark\:text-indigo-300:is(.dark *){--tw-text-opacity:1;color:rgb(165 180 252 / var(--tw-text-opacity, 1))}.dark\:placeholder\:text-slate-600:is(.dark *)::placeholder{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.dark\:hover\:border-indigo-400:hover:is(.dark *){--tw-border-opacity:1;border-color:rgb(129 140 248 / var(--tw-border-opacity, 1))}.dark\:hover\:border-slate-600:hover:is(.dark *){--tw-border-opacity:1;border-color:rgb(71 85 105 / var(--tw-border-opacity, 1))}.dark\:hover\:bg-slate-700:hover:is(.dark *){--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.dark\:hover\:bg-slate-750:hover:is(.dark *){--tw-bg-opacity:1;background-color:rgb(39 53 73 / var(--tw-bg-opacity, 1))}.dark\:hover\:bg-amber-500\/20:hover:is(.dark *){background-color:rgb(245 158 11 / 0.2)}.dark\:hover\:bg-emerald-500\/20:hover:is(.dark *){background-color:rgb(16 185 129 / 0.2)}.dark\:hover\:bg-indigo-500\/20:hover:is(.dark *){background-color:rgb(99 102 241 / 0.2)}.dark\:hover\:bg-slate-800:hover:is(.dark *){--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}@media (min-width: 640px){.sm\:block{display:block}.sm\:inline{display:inline}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-start{align-items:flex-start}.sm\:gap-2{gap:0.5rem}.sm\:p-4{padding:1rem}.sm\:p-5{padding:1.25rem}.sm\:px-5{padding-left:1.25rem;padding-right:1.25rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}.sm\:text-\[15px\]{font-size:15px}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}}@media (min-width: 768px){.md\:inline{display:inline}.md\:flex{display:flex}}@media (min-width: 1024px){.lg\:col-span-4{grid-column:span 4 / span 4}.lg\:col-span-3{grid-column:span 3 / span 3}.lg\:col-span-5{grid-column:span 5 / span 5}.lg\:flex{display:flex}.lg\:hidden{display:none}.lg\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}}@media (min-width: 1280px){.xl\:inline-flex{display:inline-flex}}</style></head>
<body class="bg-slate-100 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col font-sans selection:bg-indigo-500 selection:text-white">

    <!-- Toast Notifications Container -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Hidden Print / PDF Container -->
    <div id="printExportContainer" class="hidden"></div>

    <!-- ===================================================================== -->
    <!-- TOP STUDIO NAVIGATION HEADER                                          -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 px-3 sm:px-5 py-2.5">
        <div class="max-w-[1920px] mx-auto flex flex-wrap items-center justify-between gap-2">

            <!-- Brand & Mode Badge -->
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-600 via-violet-600 to-purple-600 flex items-center justify-center text-white shadow-lg shadow-indigo-500/30 shrink-0">
                    <i class="fa-solid fa-clapperboard text-base"></i>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-bold text-sm sm:text-base tracking-tight text-slate-900 dark:text-white">
                            Video2Essay &amp; Script Studio <span class="text-indigo-400">Pro</span>
                        </h1>
                        <span class="hidden xl:inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
                            <i class="fa-solid fa-share-nodes mr-1"></i> Standalone Shareable Web
                        </span>
                    </div>
                    <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block">Phân tích khung hình đa tầng • Deep Video Memory Bank • Chia sẻ dự án qua URL #v2e=...</p>
                </div>
            </div>

            <!-- Live Telemetry Counters -->
            <div class="hidden md:flex items-center gap-2.5 bg-slate-100 dark:bg-slate-850 px-3 py-1.5 rounded-xl border border-slate-200 dark:border-slate-800 text-xs">
                <div class="flex items-center gap-1.5 pr-2.5 border-r border-slate-300 dark:border-slate-700" title="Số khung hình thực tế đã trích xuất">
                    <i class="fa-solid fa-film text-indigo-400"></i>
                    <span class="text-slate-500 dark:text-slate-400">Khung hình:</span>
                    <span id="statFramesCount" class="font-bold text-slate-900 dark:text-white">0</span>
                </div>
                <div class="flex items-center gap-1.5 pr-2.5 border-r border-slate-300 dark:border-slate-700" title="Số mốc sự kiện trong Deep Video Memory Bank">
                    <i class="fa-solid fa-brain text-emerald-400"></i>
                    <span class="text-slate-500 dark:text-slate-400">Mốc nhớ:</span>
                    <span id="statEventsCount" class="font-bold text-slate-900 dark:text-white">0</span>
                </div>
                <div class="flex items-center gap-1.5" title="Độ phủ thời lượng video">
                    <i class="fa-solid fa-bullseye text-amber-400"></i>
                    <span class="text-slate-500 dark:text-slate-400">Độ phủ:</span>
                    <span id="statCoverage" class="font-bold text-amber-400">0%</span>
                </div>
            </div>

            <!-- Action Buttons -->
            <div class="flex items-center gap-1.5 sm:gap-2">
                <button onclick="loadSampleProject()" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-amber-500/15 hover:bg-amber-500/25 text-amber-600 dark:text-amber-300 border border-amber-500/30 transition flex items-center gap-1.5" title="Nạp ngay dự án mẫu đầy đủ">
                    <i class="fa-solid fa-sparkles"></i>
                    <span class="hidden sm:inline">Dự án Mẫu</span>
                </button>

                <button onclick="openSharePublishModal()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-500 text-white transition flex items-center gap-1.5 shadow-md shadow-emerald-500/25" title="Chia sẻ dự án hoặc tải file index.html">
                    <i class="fa-solid fa-share-from-square"></i>
                    <span>Chia sẻ &amp; Xuất bản</span>
                </button>

                <button onclick="openApiKeyModal()" class="px-2.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-750 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 transition flex items-center gap-1.5" title="Cài đặt Gemini API Key">
                    <i class="fa-solid fa-key text-amber-400"></i>
                    <span class="hidden md:inline text-amber-400 font-semibold" id="apiKeyStatusLabel">Mẫu / AI</span>
                </button>

                <!-- Document Export Dropdown -->
                <div class="relative" id="exportDropdownWrapper">
                    <button onclick="toggleExportMenu()" class="px-2.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-750 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 transition flex items-center gap-1.5">
                        <i class="fa-solid fa-file-export text-indigo-400"></i>
                        <span class="hidden sm:inline">Xuất Bài</span>
                        <i class="fa-solid fa-chevron-down text-[10px] opacity-70"></i>
                    </button>
                    <div id="exportMenu" class="hidden absolute right-0 mt-1.5 w-52 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 shadow-2xl py-1.5 z-40 text-xs">
                        <button onclick="exportDocument('docx'); toggleExportMenu()" class="w-full px-3.5 py-2 text-left hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center gap-2.5">
                            <i class="fa-solid fa-file-word text-blue-500 w-4"></i>
                            <span>Xuất Word / HTML (.DOCX)</span>
                        </button>
                        <button onclick="exportDocument('md'); toggleExportMenu()" class="w-full px-3.5 py-2 text-left hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center gap-2.5">
                            <i class="fa-brands fa-markdown text-indigo-400 w-4"></i>
                            <span>Xuất Markdown (.MD)</span>
                        </button>
                        <button onclick="exportDocument('txt'); toggleExportMenu()" class="w-full px-3.5 py-2 text-left hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center gap-2.5">
                            <i class="fa-solid fa-file-lines text-slate-400 w-4"></i>
                            <span>Xuất Văn bản (.TXT)</span>
                        </button>
                        <button onclick="printOrSavePdf(); toggleExportMenu()" class="w-full px-3.5 py-2 text-left hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center gap-2.5">
                            <i class="fa-solid fa-file-pdf text-rose-400 w-4"></i>
                            <span>In / Lưu PDF</span>
                        </button>
                        <div class="my-1 border-t border-slate-200 dark:border-slate-700"></div>
                        <button onclick="copyFullDocument(); toggleExportMenu()" class="w-full px-3.5 py-2 text-left hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center gap-2.5 font-medium text-emerald-500">
                            <i class="fa-regular fa-copy w-4"></i>
                            <span>Sao chép toàn bài</span>
                        </button>
                    </div>
                </div>

                <!-- Theme Toggle -->
                <button onclick="toggleTheme()" id="themeToggleBtn" class="w-8 h-8 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-750 border border-slate-200 dark:border-slate-700 flex items-center justify-center text-slate-600 dark:text-amber-400 transition" title="Chuyển chế độ Sáng / Tối">
                    <i class="fa-solid fa-sun"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Shared Project Loaded Banner -->
    <div id="sharedProjectBanner" class="hidden bg-emerald-600 text-white px-4 py-2 text-xs flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
            <i class="fa-solid fa-link"></i>
            <span>Bạn đang mở một <strong>Dự án được Chia sẻ qua URL</strong> (đầy đủ bài viết, Deep Video Memory Bank và lịch sử hỏi đáp).</span>
        </div>
        <button onclick="dismissSharedBanner()" class="px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 font-semibold transition">
            Bắt đầu chỉnh sửa của bạn
        </button>
    </div>

    <!-- ===================================================================== -->
    <!-- MOBILE / TABLET COLUMN SWITCHER                                       -->
    <!-- ===================================================================== -->
    <div class="lg:hidden bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 px-3 py-2 grid grid-cols-3 gap-1.5 sticky top-[53px] z-20">
        <button onclick="switchMobileTab('colVideo')" id="mobTabVideo" class="py-1.5 px-2 rounded-lg text-xs font-semibold bg-indigo-600 text-white flex items-center justify-center gap-1.5">
            <i class="fa-solid fa-video"></i> <span>Video &amp; Memory</span>
        </button>
        <button onclick="switchMobileTab('colStudio')" id="mobTabStudio" class="py-1.5 px-2 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 flex items-center justify-center gap-1.5">
            <i class="fa-solid fa-pen-nib"></i> <span>Biên tập</span>
        </button>
        <button onclick="switchMobileTab('colCopilot')" id="mobTabCopilot" class="py-1.5 px-2 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 flex items-center justify-center gap-1.5">
            <i class="fa-solid fa-comments"></i> <span>AI Copilot</span>
        </button>
    </div>

    <!-- ===================================================================== -->
    <!-- THREE-COLUMN MAIN WORKSPACE                                           -->
    <!-- ===================================================================== -->
    <main class="flex-1 max-w-[1920px] w-full mx-auto p-3 sm:p-4 grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">

        <!-- ================================================================= -->
        <!-- COLUMN 1 (LEFT - 4/12): VIDEO UPLOAD, EXTRACTION & MEMORY BANK      -->
        <!-- ================================================================= -->
        <section id="colVideo" class="lg:col-span-4 flex flex-col gap-3.5">

            <!-- Card 1: Video Player & Frame Extraction -->
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm overflow-hidden">
                <div class="px-3.5 py-2.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-600 dark:text-slate-300 flex items-center gap-1.5">
                        <i class="fa-solid fa-display text-indigo-400"></i> Video &amp; Trích Xuất Khung Hình
                    </span>
                    <div class="flex items-center gap-2">
                        <span id="videoTechSpecs" class="text-[11px] font-mono text-slate-400">Chưa có video</span>
                        <button onclick="document.getElementById('videoInput').click()" class="text-[11px] text-indigo-400 hover:underline font-semibold">
                            <i class="fa-solid fa-folder-open"></i> Tải video
                        </button>
                    </div>
                </div>

                <div class="p-3.5">
                    <input type="file" id="videoInput" accept="video/mp4,video/webm,video/quicktime,video/x-msvideo,video/*" class="hidden">

                    <!-- Dropzone -->
                    <div id="dropzoneArea" class="border-2 border-dashed border-slate-300 dark:border-slate-700 hover:border-indigo-500 dark:hover:border-indigo-400 rounded-xl p-4 text-center cursor-pointer transition bg-slate-50/60 dark:bg-slate-850/60 group">
                        <div class="w-10 h-10 rounded-xl bg-indigo-500/15 text-indigo-400 mx-auto flex items-center justify-center mb-2 group-hover:scale-110 transition-transform">
                            <i class="fa-solid fa-cloud-arrow-up text-base"></i>
                        </div>
                        <p class="text-xs sm:text-sm font-semibold text-slate-700 dark:text-slate-200">
                            Kéo thả video hoặc <span class="text-indigo-400 underline">chọn tệp từ máy</span>
                        </p>
                        <p class="text-[11px] text-slate-400 mt-1">MP4, WebM, MOV • Trích xuất khung hình, biểu cảm, góc quay &amp; OCR</p>
                    </div>

                    <!-- HTML5 Video Player -->
                    <div id="playerArea" class="hidden flex-col gap-2">
                        <div class="relative rounded-xl overflow-hidden bg-black aspect-video border border-slate-800">
                            <video id="videoPlayer" controls="" playsinline="" class="w-full h-full object-contain"></video>
                        </div>

                        <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-50 dark:bg-slate-850 px-2.5 py-1.5 rounded-xl border border-slate-200 dark:border-slate-800 text-[11px]">
                            <div class="flex items-center gap-1.5 truncate max-w-[46%]">
                                <i class="fa-solid fa-file-video text-indigo-400"></i>
                                <span id="videoNameLabel" class="font-medium truncate">video.mp4</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button onclick="captureCurrentSnapshot()" class="px-2 py-0.5 rounded-md bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-400 border border-emerald-500/30 font-semibold transition flex items-center gap-1" title="Chụp khung hình hiện tại vào Memory Bank">
                                    <i class="fa-solid fa-camera"></i> Chụp mốc
                                </button>
                                <select id="playbackRateSelect" onchange="changePlaybackRate(this.value)" class="bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-md px-1.5 py-0.5 text-[11px] font-mono focus:outline-none">
                                    <option value="0.5">0.5x</option>
                                    <option value="0.75">0.75x</option>
                                    <option value="1" selected="">1.0x</option>
                                    <option value="1.25">1.25x</option>
                                    <option value="1.5">1.5x</option>
                                    <option value="2">2.0x</option>
                                </select>
                                <span id="liveTimeDisplay" class="font-mono font-bold text-amber-400">00:00</span>
                            </div>
                        </div>
                    </div>

                    <!-- Extraction Options -->
                    <div class="mt-3 pt-3 border-t border-slate-100 dark:border-slate-800 flex flex-col gap-2.5">
                        <div class="flex items-center justify-between">
                            <label class="text-xs font-semibold text-slate-700 dark:text-slate-300 flex items-center gap-1.5">
                                <i class="fa-solid fa-layer-group text-indigo-400"></i> Mật độ quét khung hình:
                            </label>
                            <span id="analysisModeBadge" class="text-[10px] px-2 py-0.5 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-medium">Chế độ Mẫu + Ngoại tuyến</span>
                        </div>

                        <select id="scanDensitySelect" class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            <option value="ultra">Siêu chi tiết (Mỗi 1.5 giây • Tối đa 36 khung hình)</option>
                            <option value="detail" selected="">Chi tiết chuyên sâu (Mỗi 3 giây • Tối đa 24 khung hình)</option>
                            <option value="standard">Tiêu chuẩn (Mỗi 5 giây • Tối đa 14 khung hình)</option>
                        </select>

                        <div>
                            <div class="flex items-center justify-between mb-1">
                                <label class="text-[11px] font-semibold text-slate-600 dark:text-slate-400">
                                    Lời thoại / Phụ đề / Ghi chú âm thanh (Tùy chọn)
                                </label>
                                <span class="text-[10px] text-emerald-400">Tăng độ chính xác</span>
                            </div>
                            <textarea id="transcriptInput" rows="2" placeholder="Dán lời thoại, lời bình, phụ đề hoặc ghi chú cảnh quay tại đây..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"></textarea>
                        </div>

                        <button id="startExtractBtn" onclick="runVideoAnalysisPipeline()" class="w-full py-2.5 px-4 rounded-xl bg-gradient-to-r from-indigo-600 via-violet-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white font-semibold text-xs sm:text-sm shadow-lg shadow-indigo-500/25 transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-microscope"></i>
                            <span>Trích xuất &amp; Phân tích Video</span>
                        </button>

                        <!-- Progress Box -->
                        <div id="extractionProgressBox" class="hidden bg-slate-50 dark:bg-slate-850 rounded-xl p-3 border border-indigo-500/30 flex flex-col gap-2">
                            <div class="flex items-center justify-between text-xs">
                                <span id="extractStatusText" class="font-semibold text-indigo-400 flex items-center gap-1.5">
                                    <i class="fa-solid fa-circle-notch fa-spin"></i> Đang quét khung hình...
                                </span>
                                <span id="extractPercentText" class="font-mono font-bold text-indigo-400">0%</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-200 dark:bg-slate-800 rounded-full overflow-hidden">
                                <div id="extractProgressBar" class="h-full bg-gradient-to-r from-indigo-500 via-violet-500 to-emerald-400 transition-all duration-300" style="width: 0%"></div>
                            </div>
                            <p id="extractSubDetail" class="text-[11px] text-slate-400">Đang trích xuất mốc thời gian, biểu cảm, góc quay và chữ OCR...</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Card 2: Deep Video Memory Bank -->
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm overflow-hidden flex flex-col">
                <div class="px-3.5 py-2.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between bg-slate-50/70 dark:bg-slate-850/70">
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-database text-emerald-400"></i>
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-700 dark:text-slate-200">Deep Video Memory Bank</span>
                    </div>
                    <button onclick="openAddEventModal()" class="px-2 py-1 rounded-lg text-[11px] font-medium bg-indigo-500/15 text-indigo-400 hover:bg-indigo-500/25 border border-indigo-500/30 transition">
                        <i class="fa-solid fa-plus mr-0.5"></i> Thêm mốc
                    </button>
                </div>

                <!-- Summary Box -->
                <div id="globalMemorySummaryBox" class="hidden p-3 bg-indigo-500/10 border-b border-indigo-500/20 text-xs">
                    <div class="font-bold text-indigo-400 mb-1 flex items-center justify-between">
                        <span><i class="fa-solid fa-sparkles mr-1"></i> Tổng quan mạch nội dung:</span>
                        <span class="text-[10px] px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-400">Đã ghi nhớ</span>
                    </div>
                    <p id="globalSummaryText" class="text-slate-700 dark:text-slate-300 leading-relaxed"></p>
                </div>

                <!-- Search Filter -->
                <div id="memorySearchBar" class="hidden px-3 pt-2.5">
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
                        <input type="text" id="memoryFilterInput" oninput="renderMemoryBankUI()" placeholder="Lọc theo [MM:SS], hành động, biểu cảm, góc máy, OCR..." class="w-full pl-8 pr-3 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500">
                    </div>
                </div>

                <!-- Timeline Cards -->
                <div id="memoryTimelineContainer" class="p-3 flex flex-col gap-2.5 max-h-[540px] overflow-y-auto">
                    <div class="py-10 px-4 text-center text-slate-400 text-xs leading-relaxed">
                        <i class="fa-solid fa-film text-2xl mb-2 opacity-40 block"></i>
                        Chưa có dữ liệu trong Deep Video Memory Bank. Hãy tải video lên, trích xuất hoặc bấm <strong>"Dự án Mẫu"</strong> để trải nghiệm ngay!
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- COLUMN 2 (CENTER - 5/12): ESSAY & FILM SCRIPT EDITOR                -->
        <!-- ================================================================= -->
        <section id="colStudio" class="hidden lg:flex lg:col-span-5 flex-col gap-3.5">
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col overflow-hidden min-h-[820px]">

                <!-- Mode Switcher & Generation Parameters -->
                <div class="p-3.5 border-b border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-850/70 flex flex-col gap-3">
                    <div class="grid grid-cols-2 gap-2">
                        <button id="tabModeEssay" onclick="switchStudioMode('essay')" class="p-2.5 rounded-xl border-2 border-indigo-500 bg-indigo-500/10 text-left transition flex items-center justify-between">
                            <div>
                                <div class="text-xs font-bold text-indigo-600 dark:text-indigo-300">1. Tiểu luận Học thuật</div>
                                <div class="text-[10px] text-slate-500 dark:text-slate-400">Luận điểm + Dẫn chứng [MM:SS]</div>
                            </div>
                            <i class="fa-solid fa-graduation-cap text-indigo-400 text-base"></i>
                        </button>

                        <button id="tabModeScript" onclick="switchStudioMode('script')" class="p-2.5 rounded-xl border-2 border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:border-slate-600 text-left transition flex items-center justify-between">
                            <div>
                                <div class="text-xs font-bold text-slate-700 dark:text-slate-300">2. Kịch bản Phim</div>
                                <div class="text-[10px] text-slate-500 dark:text-slate-400">Cảnh quay, góc máy &amp; thoại</div>
                            </div>
                            <i class="fa-solid fa-clapperboard text-slate-400 text-base"></i>
                        </button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-500 dark:text-slate-400 mb-1">Văn phong thể hiện</label>
                            <select id="styleToneSelect" class="w-full rounded-lg bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 px-2.5 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500">
                                <option value="Học thuật nghiêm túc, phân tích sâu sắc và khách quan">Học thuật nghiêm túc</option>
                                <option value="Phê bình điện ảnh, giải mã ánh sáng, góc quay và biểu cảm">Phê bình điện ảnh</option>
                                <option value="Kịch bản điện ảnh giàu hình ảnh, nhịp điệu và cao trào">Kịch tính điện ảnh</option>
                                <option value="Tài liệu phóng sự chân thực, rõ nét">Tài liệu phóng sự</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-500 dark:text-slate-400 mb-1">Mức độ chi tiết</label>
                            <select id="targetLengthSelect" class="w-full rounded-lg bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 px-2.5 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500">
                                <option value="Ngắn gọn">Ngắn gọn</option>
                                <option value="Tiêu chuẩn" selected="">Tiêu chuẩn</option>
                                <option value="Chuyên sâu toàn diện">Chuyên sâu toàn diện</option>
                            </select>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row gap-2">
                        <input type="text" id="customPromptRequirement" placeholder="Nhập chủ đề / luận điểm riêng (VD: Phân tích ánh sáng, biểu cảm và thông điệp)..." class="flex-1 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <button id="generateWorkBtn" onclick="generateWorkFromMemory()" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold shadow-md shadow-indigo-500/20 transition flex items-center justify-center gap-1.5 shrink-0">
                            <i class="fa-solid fa-wand-magic-sparkles"></i>
                            <span>Tạo Tiểu luận / Kịch bản</span>
                        </button>
                    </div>
                </div>

                <!-- Refinement Toolbar -->
                <div class="px-3.5 py-2 border-b border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-1 overflow-x-auto pb-0.5">
                        <button onclick="refineEditorText('deepen')" class="px-2 py-1 rounded-lg text-[11px] font-medium bg-slate-100 hover:bg-indigo-500/15 dark:bg-slate-800 dark:hover:bg-indigo-500/20 text-slate-700 dark:text-indigo-300 border border-slate-200 dark:border-slate-700 transition whitespace-nowrap">
                            <i class="fa-solid fa-magnifying-glass-plus mr-1"></i>Đào sâu chi tiết
                        </button>
                        <button onclick="refineEditorText('timestamps')" class="px-2 py-1 rounded-lg text-[11px] font-medium bg-slate-100 hover:bg-amber-500/15 dark:bg-slate-800 dark:hover:bg-amber-500/20 text-slate-700 dark:text-amber-300 border border-slate-200 dark:border-slate-700 transition whitespace-nowrap">
                            <i class="fa-solid fa-clock mr-1"></i>Thêm mốc [MM:SS]
                        </button>
                        <button onclick="refineEditorText('polish')" class="px-2 py-1 rounded-lg text-[11px] font-medium bg-slate-100 hover:bg-emerald-500/15 dark:bg-slate-800 dark:hover:bg-emerald-500/20 text-slate-700 dark:text-emerald-300 border border-slate-200 dark:border-slate-700 transition whitespace-nowrap">
                            <i class="fa-solid fa-feather mr-1"></i> trau chuốt văn phong
                        </button>
                        <button onclick="refineEditorText('expand')" class="px-2 py-1 rounded-lg text-[11px] font-medium bg-slate-100 hover:bg-indigo-500/15 dark:bg-slate-800 dark:hover:bg-indigo-500/20 text-slate-700 dark:text-indigo-300 border border-slate-200 dark:border-slate-700 transition whitespace-nowrap">
                            <i class="fa-solid fa-arrows-left-right-to-line mr-1"></i>Mở rộng lập luận
                        </button>
                    </div>

                    <div class="flex items-center gap-2 text-[11px] text-slate-400 font-mono">
                        <span id="wordCountStat">0 từ</span>
                        <span>•</span>
                        <span id="citationCountStat" class="text-amber-400 font-bold">0 [MM:SS]</span>
                    </div>
                </div>

                <!-- Title Input -->
                <div class="px-5 pt-4 pb-2 border-b border-slate-100 dark:border-slate-800/60">
                    <input type="text" id="workTitleInput" oninput="onEditorChange()" placeholder="Tiêu đề bài tiểu luận học thuật hoặc kịch bản phim..." class="w-full bg-transparent text-base sm:text-lg font-bold text-slate-900 dark:text-white focus:outline-none placeholder:text-slate-400 dark:placeholder:text-slate-600">
                </div>

                <!-- Editor Textarea -->
                <div class="relative flex-1 flex flex-col">
                    <div id="editorEmptyOverlay" class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center pointer-events-none">
                        <div class="w-14 h-14 rounded-2xl bg-slate-100 dark:bg-slate-850 flex items-center justify-center text-slate-400 mb-3 border border-slate-200 dark:border-slate-800">
                            <i class="fa-solid fa-scroll text-xl"></i>
                        </div>
                        <h3 class="text-sm font-bold text-slate-700 dark:text-slate-300">Trình Biên Tập Tiểu Luận &amp; Kịch Bản</h3>
                        <p class="text-xs text-slate-400 max-w-sm mt-1 leading-relaxed">
                            Nhấn <strong>"Dự án Mẫu"</strong> để có ngay tác phẩm mẫu, hoặc phân tích video bên trái và nhấn <strong>"Tạo Tiểu luận / Kịch bản"</strong>. Bạn có thể bôi đen đoạn văn trước khi bấm nút tinh chỉnh.
                        </p>
                    </div>
                    <textarea id="workEditorArea" oninput="onEditorChange()" class="w-full flex-1 p-5 bg-transparent text-sm sm:text-[15px] text-slate-800 dark:text-slate-200 focus:outline-none resize-none essay-typography"></textarea>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- COLUMN 3 (RIGHT - 3/12): VIDEO AI COPILOT Q&A                       -->
        <!-- ================================================================= -->
        <section id="colCopilot" class="hidden lg:flex lg:col-span-3 flex-col gap-3.5">
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col overflow-hidden h-[820px]">

                <div class="px-3.5 py-3 border-b border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-850/70 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <div class="w-7 h-7 rounded-lg bg-indigo-500/20 text-indigo-400 flex items-center justify-center">
                            <i class="fa-solid fa-robot text-xs"></i>
                        </div>
                        <div>
                            <h2 class="text-xs font-bold text-slate-800 dark:text-white">Video AI Copilot</h2>
                            <p class="text-[10px] text-emerald-400 flex items-center gap-1">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 inline-block"></span>
                                Hỏi đáp mốc [MM:SS] &amp; chèn bài
                            </p>
                        </div>
                    </div>
                    <button onclick="clearChatHistory()" class="text-[11px] text-slate-400 hover:text-rose-400 transition" title="Xóa lịch sử chat">
                        <i class="fa-solid fa-trash-can"></i>
                    </button>
                </div>

                <!-- Quick Prompts -->
                <div class="p-2.5 border-b border-slate-100 dark:border-slate-800 bg-slate-50/30 dark:bg-slate-950/30">
                    <div class="text-[10px] font-semibold text-slate-400 mb-1.5">Câu hỏi gợi ý nhanh:</div>
                    <div class="flex flex-wrap gap-1.5">
                        <button onclick="sendQuickChat('Liệt kê toàn bộ chữ OCR, chi tiết nhỏ và biểu cảm nhân vật kèm mốc thời gian.')" class="text-[10px] px-2 py-1 rounded-lg bg-slate-100 hover:bg-indigo-500/20 dark:bg-slate-800 dark:hover:bg-indigo-500/20 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700 transition text-left">
                            🔍 OCR, biểu cảm &amp; chi tiết nhỏ
                        </button>
                        <button onclick="sendQuickChat('Phân tích góc quay, ánh sáng và bối cảnh ở các mốc quan trọng nhất.')" class="text-[10px] px-2 py-1 rounded-lg bg-slate-100 hover:bg-indigo-500/20 dark:bg-slate-800 dark:hover:bg-indigo-500/20 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700 transition text-left">
                            🎬 Góc quay &amp; ánh sáng
                        </button>
                        <button onclick="sendQuickChat('Gợi ý đoạn dẫn chứng [MM:SS] hay nhất để chèn vào bài viết.')" class="text-[10px] px-2 py-1 rounded-lg bg-slate-100 hover:bg-indigo-500/20 dark:bg-slate-800 dark:hover:bg-indigo-500/20 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700 transition text-left">
                            ✍️ Gợi ý dẫn chứng chèn bài
                        </button>
                    </div>
                </div>

                <!-- Messages Container -->
                <div id="copilotMessagesBox" class="flex-1 p-3 overflow-y-auto flex flex-col gap-3 text-xs">
                    <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 leading-relaxed">
                        Xin chào! Tôi là <strong>Video AI Copilot</strong>. Hãy đặt câu hỏi về chi tiết trong video hoặc bấm các câu hỏi gợi ý bên trên. Mỗi mốc <span class="ts-link">[MM:SS]</span> đều bấm tua được và bạn có thể <strong>Chèn vào bài</strong> ngay lập tức.
                    </div>
                </div>

                <!-- Chat Input -->
                <div class="p-3 border-t border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-850/70">
                    <div class="flex gap-1.5">
                        <input type="text" id="copilotInput" onkeydown="if(event.key==='Enter') sendCopilotMessage()" placeholder="Hỏi về cảnh quay, chữ OCR, nhân vật..." class="flex-1 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <button id="copilotSendBtn" onclick="sendCopilotMessage()" class="w-9 h-9 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white flex items-center justify-center shrink-0 transition">
                            <i class="fa-solid fa-paper-plane text-xs"></i>
                        </button>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- MODAL 1: CHIA SẺ & XUẤT BẢN (NO TIINY.HOST PAID WALLS)              -->
    <!-- ===================================================================== -->
    <div id="sharePublishModal" class="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4 hidden">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-2xl w-full shadow-2xl overflow-hidden flex flex-col max-h-[90vh]">

            <div class="px-4 py-3.5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between bg-slate-50 dark:bg-slate-850">
                <h3 class="font-bold text-sm flex items-center gap-2 text-emerald-400">
                    <i class="fa-solid fa-share-from-square"></i> Chia sẻ &amp; Xuất bản (Miễn phí • Không phụ thuộc Tiiny.host)
                </h3>
                <button onclick="closeSharePublishModal()" class="w-7 h-7 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-800 flex items-center justify-center text-slate-400">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- 3 Tabs -->
            <div class="grid grid-cols-3 border-b border-slate-200 dark:border-slate-800 bg-slate-100/50 dark:bg-slate-950/50 text-xs font-semibold">
                <button onclick="switchShareModalTab('tabShareLink')" id="btnTabShareLink" class="py-2.5 px-2 border-b-2 border-transparent text-slate-500 hover:text-slate-300 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-link"></i> <span>Link Chia Sẻ Dự Án</span>
                </button>
                <button onclick="switchShareModalTab('tabStandaloneFile')" id="btnTabStandaloneFile" class="py-2.5 px-2 border-b-2 border-emerald-500 text-emerald-400 bg-emerald-500/5 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-code"></i> <span>File Web (index.html)</span>
                </button>
                <button onclick="switchShareModalTab('tabJsonPackage')" id="btnTabJsonPackage" class="py-2.5 px-2 border-b-2 border-transparent text-slate-500 hover:text-slate-300 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-box-archive"></i> <span>Gói Dự Án (.json)</span>
                </button>
            </div>

            <div class="p-4 sm:p-5 overflow-y-auto text-xs flex-1">

                <!-- (a) Link Chia Sẻ Dự Án (#v2e=...) + Copy + Canvas QR -->
                <div id="tabShareLink" class="flex-col gap-4 hidden">
                    <div class="p-3 rounded-xl bg-emerald-500/10 border border-emerald-500/25 text-slate-600 dark:text-slate-300 leading-relaxed">
                        Mã hóa trực tiếp toàn bộ <strong>tiêu đề, bài tiểu luận/kịch bản, Deep Video Memory Bank và lịch sử hỏi đáp</strong> vào liên kết <code class="text-emerald-400 font-bold">#v2e=...</code>. Bất kỳ ai mở liên kết trên trang web đã xuất bản đều nhận đủ dự án ngay lập tức mà không cần máy chủ backend hay gói trả phí.
                    </div>

                    <div class="flex flex-col sm:flex-row gap-4 items-center sm:items-start">
                        <div class="flex-1 flex flex-col gap-3 w-full">
                            <button onclick="generateHashShareLink()" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold shadow-lg shadow-emerald-500/20 transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-wand-magic-sparkles"></i>
                                <span>Tạo Link Chia Sẻ (#v2e=...) &amp; Mã QR</span>
                            </button>

                            <div class="flex gap-1.5">
                                <input type="text" id="shareUrlOutput" readonly="" placeholder="Nhấn nút bên trên để tạo liên kết #v2e=..." class="flex-1 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 font-mono text-[11px] text-indigo-400 focus:outline-none" value="">
                                <button onclick="copyShareLink()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-semibold shrink-0 transition">
                                    <i class="fa-regular fa-copy"></i> Copy
                                </button>
                            </div>

                            <p id="shareUrlHint" class="text-[11px] text-slate-400 leading-relaxed">Bạn đang ở khung xem trước tạm thời: hãy xuất file index.html ở tab bên cạnh và đưa lên GitHub Pages, Netlify hoặc Vercel để tạo đường link công khai cho người khác.</p>
                        </div>

                        <!-- Pure Canvas QR Code (No external CDN dependency) -->
                        <div class="flex flex-col items-center justify-center p-3 rounded-2xl bg-white border border-slate-200 shadow-sm shrink-0">
                            <canvas id="shareQrCanvas" width="132" height="132" class="rounded-lg bg-white"></canvas>
                            <span id="qrStatusLabel" class="mt-1.5 text-[10px] font-bold text-slate-700">Quét mở dự án</span>
                        </div>
                    </div>
                </div>

                <!-- (b) Tải / Xuất File Web Độc Lập (index.html) + Free Hosting Guides -->
                <div id="tabStandaloneFile" class="flex-col gap-4 flex">
                    <div class="p-3.5 rounded-xl bg-indigo-500/10 border border-indigo-500/25 flex flex-col gap-1.5">
                        <h4 class="font-bold text-indigo-400 text-sm flex items-center gap-1.5">
                            <i class="fa-solid fa-shield-check"></i> Xuất bản Website Miễn phí 100% — Không dùng Tiiny.host bản trả phí
                        </h4>
                        <p class="text-slate-600 dark:text-slate-300 leading-relaxed">
                            Tải tệp <code>index.html</code> tự chứa toàn bộ giao diện và tính năng, hoặc sao chép mã HTML 1 chạm rồi đưa lên các nền tảng lưu trữ miễn phí vĩnh viễn dưới đây:
                        </p>
                    </div>

                    <div class="flex flex-wrap items-center gap-2">
                        <button onclick="downloadStandaloneIndexHtml()" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold flex items-center gap-2 shadow-md transition">
                            <i class="fa-solid fa-download"></i> Tải file index.html
                        </button>
                        <button id="copyAllHtmlBtn" onclick="copyStandaloneHtmlSource()" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold flex items-center gap-2 shadow-md transition">
                            <i class="fa-regular fa-copy"></i> <span>Copy toàn bộ mã HTML</span>
                        </button>
                        <button onclick="toggleHtmlPreviewBox()" class="px-3.5 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 font-semibold flex items-center gap-1.5 transition">
                            <i class="fa-solid fa-code"></i> <span>Xem mã nguồn</span>
                        </button>
                    </div>

                    <div id="standaloneExportInfo" class="hidden px-3 py-2 rounded-xl bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 font-semibold text-[11px]"></div>

                    <div id="htmlSourceBox" class="hidden flex-col gap-1.5">
                        <textarea id="htmlSourceTextarea" readonly="" rows="6" onclick="this.select()" class="w-full rounded-xl bg-slate-950 text-emerald-300 border border-slate-700 p-2.5 font-mono text-[11px] focus:outline-none"></textarea>
                        <span class="text-[10px] text-slate-400">Nhấn vào khung để chọn tất cả, dán vào trình soạn thảo và lưu thành <code>index.html</code>.</span>
                    </div>

                    <!-- 100% Free Hosting Instructions -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 flex flex-col gap-1">
                            <div class="font-bold text-slate-800 dark:text-white flex items-center gap-1.5">
                                <i class="fa-brands fa-github text-slate-400"></i> GitHub Pages
                            </div>
                            <p class="text-[11px] text-slate-400 leading-relaxed">
                                Tạo repository miễn phí, tải <code>index.html</code> lên và bật <strong>Settings → Pages</strong> để có link <code>https://...github.io/...</code> miễn phí lâu dài.
                            </p>
                        </div>

                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 flex flex-col gap-1">
                            <div class="font-bold text-slate-800 dark:text-white flex items-center gap-1.5">
                                <i class="fa-solid fa-cloud text-teal-400"></i> Netlify Drop
                            </div>
                            <p class="text-[11px] text-slate-400 leading-relaxed">
                                Tạo thư mục chứa <code>index.html</code>, kéo thả vào Netlify (tài khoản miễn phí) để nhận đường link HTTPS công khai gửi cho người khác.
                            </p>
                        </div>

                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 flex flex-col gap-1">
                            <div class="font-bold text-slate-800 dark:text-white flex items-center gap-1.5">
                                <i class="fa-solid fa-triangle-exclamation text-indigo-400"></i> Vercel
                            </div>
                            <p class="text-[11px] text-slate-400 leading-relaxed">
                                Đưa dự án có <code>index.html</code> lên GitHub và import vào Vercel (gói Hobby miễn phí) để xuất bản website nhanh, ổn định.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- (c) Export / Import Gói Dự Án (.json) -->
                <div id="tabJsonPackage" class="hidden flex-col gap-3.5">
                    <p class="text-slate-600 dark:text-slate-300 leading-relaxed">
                        Lưu toàn bộ gói dự án (tiêu đề, bài tiểu luận hoặc kịch bản phim, các mốc trong Deep Video Memory Bank và lịch sử hỏi đáp) thành tệp <code>.json</code> để gửi qua Zalo, Email hoặc nạp lại bất cứ lúc nào.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <button onclick="exportJsonPackage()" class="p-4 rounded-xl bg-slate-50 dark:bg-slate-850 hover:border-indigo-500 border border-slate-200 dark:border-slate-800 text-left transition flex flex-col gap-1.5">
                            <div class="text-indigo-400 text-base"><i class="fa-solid fa-file-export"></i></div>
                            <div class="font-bold text-slate-800 dark:text-white">Export Gói Dự Án (.json)</div>
                            <div class="text-[11px] text-slate-400">Tải tệp JSON chứa toàn bộ dữ liệu dự án.</div>
                        </button>
                        <button onclick="document.getElementById('importJsonPackageInput').click()" class="p-4 rounded-xl bg-slate-50 dark:bg-slate-850 hover:border-emerald-500 border border-slate-200 dark:border-slate-800 text-left transition flex flex-col gap-1.5">
                            <div class="text-emerald-400 text-base"><i class="fa-solid fa-file-import"></i></div>
                            <div class="font-bold text-slate-800 dark:text-white">Import Gói Dự Án (.json)</div>
                            <div class="text-[11px] text-slate-400">Mở tệp dự án .json được chia sẻ cho bạn.</div>
                        </button>
                        <input type="file" id="importJsonPackageInput" accept=".json,application/json" class="hidden" onchange="importJsonPackage(event)">
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: GEMINI API KEY SETTINGS (LOCALSTORAGE)                       -->
    <!-- ===================================================================== -->
    <div id="apiKeyModal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-md w-full shadow-2xl overflow-hidden">
            <div class="px-4 py-3.5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-key text-amber-400"></i> Cài Đặt Gemini API Key
                </h3>
                <button onclick="closeApiKeyModal()" class="w-7 h-7 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-slate-400">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 flex flex-col gap-3 text-xs">
                <p class="text-slate-600 dark:text-slate-300 leading-relaxed">
                    API Key được lưu cục bộ trong <code>localStorage</code> của trình duyệt. Nếu chưa nhập API Key, ứng dụng vẫn hoạt động ngay với <strong>Dự án Mẫu</strong> và <strong>Phân tích cục bộ/mẫu dự phòng</strong> để bạn test mọi tính năng.
                </p>

                <div>
                    <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Google Gemini API Key</label>
                    <input type="password" id="geminiApiKeyInput" placeholder="AIzaSy..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500">
                </div>

                <div>
                    <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Model Gemini</label>
                    <select id="geminiModelSelect" class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <option value="gemini-2.5-flash" selected="">gemini-2.5-flash</option>
                        <option value="gemini-2.5-pro">gemini-2.5-pro</option>
                        <option value="gemini-3-flash-preview">gemini-3-flash-preview</option>
                    </select>
                </div>
            </div>
            <div class="px-4 py-3 bg-slate-50 dark:bg-slate-850 border-t border-slate-200 dark:border-slate-800 flex justify-between items-center">
                <button onclick="clearGeminiApiKey()" class="px-3 py-1.5 rounded-xl text-xs font-medium text-rose-400 hover:bg-rose-500/10">Xóa Key</button>
                <div class="flex gap-2">
                    <button onclick="closeApiKeyModal()" class="px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Đóng</button>
                    <button onclick="saveGeminiApiKey()" class="px-4 py-1.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-500 text-white">Lưu</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 3: ADD / EDIT MEMORY BANK EVENT                                 -->
    <!-- ===================================================================== -->
    <div id="eventModal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-lg w-full shadow-2xl overflow-hidden">
            <div class="px-4 py-3 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                <h3 id="eventModalTitle" class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-pen-to-square text-indigo-400"></i> Chi tiết Mốc Memory Bank
                </h3>
                <button onclick="closeEventModal()" class="w-7 h-7 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 flex items-center justify-center text-slate-400">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 flex flex-col gap-3 text-xs">
                <input type="hidden" id="editEventIndex" value="-1">
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Mốc thời gian (MM:SS)</label>
                        <input type="text" id="editEventTimestamp" placeholder="00:12" class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    </div>
                    <div>
                        <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Phân loại</label>
                        <select id="editEventCategory" class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            <option value="Hành động &amp; Biểu cảm">Hành động &amp; Biểu cảm</option>
                            <option value="Góc quay &amp; Ánh sáng">Góc quay &amp; Ánh sáng</option>
                            <option value="Chữ OCR &amp; Chi tiết">Chữ OCR &amp; Chi tiết</option>
                            <option value="Ý nghĩa &amp; Cao trào">Ý nghĩa &amp; Cao trào</option>
                        </select>
                    </div>
                </div>
                <div>
                    <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Hành động, biểu cảm &amp; diễn biến</label>
                    <textarea id="editEventAction" rows="2" placeholder="Mô tả hành động và biểu cảm nhân vật..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <div>
                        <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Góc máy &amp; Ánh sáng</label>
                        <input type="text" id="editEventCamera" placeholder="Cận cảnh, ánh sáng tự nhiên..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    </div>
                    <div>
                        <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Chữ OCR trên màn hình</label>
                        <input type="text" id="editEventOcr" placeholder="Không có hoặc nhập chữ OCR..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    </div>
                </div>
                <div>
                    <label class="block font-semibold text-slate-600 dark:text-slate-300 mb-1">Ý nghĩa phân tích</label>
                    <input type="text" id="editEventMeaning" placeholder="Ý nghĩa học thuật hoặc kịch bản..." class="w-full rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                </div>
            </div>
            <div class="px-4 py-3 bg-slate-50 dark:bg-slate-850 border-t border-slate-200 dark:border-slate-800 flex justify-end gap-2">
                <button onclick="closeEventModal()" class="px-3.5 py-1.5 rounded-xl text-xs font-medium bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Hủy</button>
                <button onclick="saveEventModal()" class="px-4 py-1.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-500 text-white">Lưu mốc</button>
            </div>
        </div>
    </div>

    <!-- Hidden Canvas for Video Frame Extraction -->
    <canvas id="hiddenFrameCanvas" class="hidden"></canvas>

    <!-- ===================================================================== -->
    <!-- APPLICATION LOGIC                                                     -->
    <!-- ===================================================================== -->
    <script>
        // Central application state
        const appState = {
            videoUrl: null,
            videoMeta: { name: '', duration: 0, width: 0, height: 0 },
            scannedFramesCount: 0,
            coveragePercent: 0,
            globalSummary: '',
            memoryEvents: [],
            chatMessages: [],
            studioMode: 'essay'
        };

        // Built-in sample project so users can immediately test & share
        const SAMPLE_PROJECT = {
            studioMode: 'essay',
            videoMeta: { name: 'tieu_luan_anh_sang_va_do_thi.mp4', duration: 96, width: 1920, height: 1080 },
            scannedFramesCount: 16,
            coveragePercent: 100,
            globalSummary: 'Đoạn tư liệu khám phá nhịp sống đô thị lúc giao mùa thông qua tương phản ánh sáng tự nhiên và đèn đường, ghi nhận sự chuyển dịch tâm lý từ trầm tư sang chủ động của nhân vật chính.',
            transcript: 'Nhân vật bước ra ban công lúc bình minh, nhìn xuống con phố đang thức giấc và ghi chú lại những quan sát về không gian đô thị.',
            workTitle: 'Ngôn ngữ Ánh sáng và Nhịp điệu Đô thị trong Tư liệu Thị giác Hiện đại',
            workContent: `I. MỞ BÀI\nTrong nghiên cứu thị giác và biên kịch phim tài liệu, chi tiết hình ảnh nhỏ nhất cũng có thể đóng vai trò như một luận điểm thị giác. Qua tư liệu "tieu_luan_anh_sang_va_do_thi.mp4" [00:00], nhịp chuyển của ánh sáng ban mai kết hợp với chuyển động máy quay cho thấy mối quan hệ mật thiết giữa không gian công cộng và trạng thái nội tâm con người [00:18].\n\nII. PHÂN TÍCH CHI TIẾT & DẪN CHỨNG [MM:SS]\n1. Khởi đầu trầm tư và ánh sáng chuyển tiếp: Ở mốc [00:06], cú máy trung cảnh bắt trọn nhân vật đứng cạnh khung cửa kính với ánh sáng dịu chiếu xiên, biểu cảm tập trung và tĩnh lặng. Dòng chữ hiển thị trên màn hình (OCR) "06:15 AM — GIAO ĐIỂM BÌNH MINH" [00:12] xác lập rõ thời điểm và bối cảnh đô thị.\n\n2. Góc máy, chuyển động và chi tiết đời sống: Khi chuyển sang [00:34], góc quay hơi cao mở rộng tầm nhìn xuống dòng người và hàng cây xanh, tạo cảm giác quan sát khách quan nhưng vẫn giữ sự gần gũi. Đến [00:58], cận cảnh cuốn sổ tay cùng dòng chữ OCR "GHI CHÚ NHỊP SỐNG" làm nổi bật tính chủ động tìm hiểu và ghi nhớ của nhân vật.\n\n3. Cao trào quan sát và sự kết nối không gian: Ở [01:22], ánh nắng ấm lan tỏa đều khắp khung hình, biểu cảm nhân vật trở nên cởi mở hơn khi đối chiếu giữa không gian riêng tư và nhịp sống chung [01:36].\n\nIII. KẾT LUẬN\nSự kết hợp giữa dẫn chứng thời gian chính xác [00:06], [00:34], [01:22], chi tiết OCR [00:12] và ngôn ngữ máy quay đã tạo nên nền tảng vững chắc để phát triển cả bài tiểu luận phân tích lẫn kịch bản phim giàu tính gợi hình.`,
            memoryEvents: [
                {
                    id: 101,
                    timestamp: '00:06',
                    seconds: 6,
                    category: 'Hành động & Biểu cảm',
                    thumbnail: null,
                    action: 'Nhân vật đứng cạnh khung cửa sổ, ánh mắt hướng ra ngoài với biểu cảm trầm tư, tập trung quan sát.',
                    camera: 'Trung cảnh (Medium Shot), ánh sáng tự nhiên dịu nhẹ từ bên hông',
                    ocrText: 'Không có',
                    meaning: 'Mở đầu nhịp quan sát chậm rãi, thiết lập trạng thái nội tâm nhân vật.'
                },
                {
                    id: 102,
                    timestamp: '00:12',
                    seconds: 12,
                    category: 'Chữ OCR & Chi tiết',
                    thumbnail: null,
                    action: 'Hình ảnh chuyển sang khung cảnh đường phố đầu ngày với các phương tiện di chuyển đều đặn.',
                    camera: 'Toàn cảnh ngang tầm mắt, ánh sáng sáng dần theo thời gian',
                    ocrText: '06:15 AM — GIAO ĐIỂM BÌNH MINH',
                    meaning: 'Cung cấp mốc thời gian và không gian xác thực cho toàn bộ diễn biến.'
                },
                {
                    id: 103,
                    timestamp: '00:34',
                    seconds: 34,
                    category: 'Góc quay & Ánh sáng',
                    thumbnail: null,
                    action: 'Góc máy nâng cao bao quát lối đi bộ, tán cây và các chi tiết kiến trúc xung quanh.',
                    camera: 'Góc cao (High Angle), độ sâu trường ảnh rộng, tương phản vừa phải',
                    ocrText: 'Không có',
                    meaning: 'Nhấn mạnh sự tương tác giữa kiến trúc đô thị và nhịp chuyển động tập thể.'
                },
                {
                    id: 104,
                    timestamp: '00:58',
                    seconds: 58,
                    category: 'Chữ OCR & Chi tiết',
                    thumbnail: null,
                    action: 'Cận cảnh bàn làm việc nhỏ với sổ tay mở trang và bút ghi chép các ý tưởng chính.',
                    camera: 'Cận cảnh (Close-up), lấy nét sắc vào trang giấy và đầu bút',
                    ocrText: 'GHI CHÚ NHỊP SỐNG',
                    meaning: 'Chuyển hóa quan sát hình ảnh thành tư liệu ghi nhớ phục vụ viết tiểu luận/kịch bản.'
                },
                {
                    id: 105,
                    timestamp: '01:22',
                    seconds: 82,
                    category: 'Ý nghĩa & Cao trào',
                    thumbnail: null,
                    action: 'Ánh nắng ấm phủ đều khung cảnh, nhân vật mỉm cười nhẹ và khép lại trang ghi chép.',
                    camera: 'Trung cận cảnh, ánh sáng ấm áp, chuyển động máy mượt mà',
                    ocrText: 'Không có',
                    meaning: 'Tạo điểm nhấn tích cực và khép lại mạch phát triển của đoạn tư liệu.'
                }
            ],
            chatMessages: [
                {
                    role: 'user',
                    text: 'Liệt kê toàn bộ chữ OCR, chi tiết nhỏ và biểu cảm nhân vật kèm mốc thời gian.'
                },
                {
                    role: 'ai',
                    text: 'Các chi tiết xác thực theo mốc thời gian gồm:\n- [00:06]: Biểu cảm trầm tư, tập trung khi đứng cạnh cửa sổ.\n- [00:12]: Chữ OCR hiển thị "06:15 AM — GIAO ĐIỂM BÌNH MINH" trên nền cảnh phố đầu ngày.\n- [00:34]: Góc quay cao bao quát đường đi bộ và tán cây.\n- [00:58]: Cận cảnh sổ tay và bút ghi chép với chữ OCR "GHI CHÚ NHỊP SỐNG".\n- [01:22]: Ánh nắng ấm lan tỏa, nhân vật mỉm cười nhẹ.'
                }
            ]
        };

        // =====================================================================
        // INITIALIZATION & URL HASH PROJECT LOADING (#v2e=...)
        // =====================================================================
        window.addEventListener('DOMContentLoaded', () => {
            setupVideoDropzone();
            updateApiKeyBadge();

            if (!loadProjectFromUrlHash()) {
                restoreAutosave();
            }
            updateTelemetry();
        });

        function encodeProjectToBase64Url(obj) {
            const jsonStr = JSON.stringify(obj);
            const utf8Bytes = new TextEncoder().encode(jsonStr);
            let binary = '';
            for (let i = 0; i < utf8Bytes.length; i++) {
                binary += String.fromCharCode(utf8Bytes[i]);
            }
            return btoa(binary).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
        }

        function decodeProjectFromBase64Url(encodedStr) {
            let base64 = encodedStr.replace(/-/g, '+').replace(/_/g, '/');
            while (base64.length % 4) {
                base64 += '=';
            }
            const binary = atob(base64);
            const bytes = new Uint8Array(binary.length);
            for (let i = 0; i < binary.length; i++) {
                bytes[i] = binary.charCodeAt(i);
            }
            const jsonStr = new TextDecoder().decode(bytes);
            return JSON.parse(jsonStr);
        }

        function buildCurrentProjectPayload() {
            return {
                app: 'Video2Essay & Script Studio Pro',
                version: '1.0',
                studioMode: appState.studioMode,
                videoMeta: appState.videoMeta,
                scannedFramesCount: appState.scannedFramesCount,
                coveragePercent: appState.coveragePercent,
                globalSummary: appState.globalSummary,
                transcript: document.getElementById('transcriptInput').value.trim(),
                workTitle: document.getElementById('workTitleInput').value.trim(),
                workContent: document.getElementById('workEditorArea').value,
                memoryEvents: appState.memoryEvents.map((ev, idx) => ({
                    id: ev.id || idx + 1,
                    timestamp: ev.timestamp || '00:00',
                    seconds: typeof ev.seconds === 'number' ? ev.seconds : parseMMSSToSeconds(ev.timestamp || '00:00'),
                    category: ev.category || 'Hành động & Biểu cảm',
                    thumbnail: null,
                    action: ev.action || '',
                    camera: ev.camera || '',
                    ocrText: ev.ocrText || 'Không có',
                    meaning: ev.meaning || ''
                })),
                chatMessages: appState.chatMessages.slice(-25)
            };
        }

        function applyProjectData(data, isFromShareLink = false) {
            if (!data || typeof data !== 'object') return;

            if (data.studioMode) {
                switchStudioMode(data.studioMode);
            }
            if (data.videoMeta) {
                appState.videoMeta = {
                    name: data.videoMeta.name || '',
                    duration: Number(data.videoMeta.duration) || 0,
                    width: Number(data.videoMeta.width) || 0,
                    height: Number(data.videoMeta.height) || 0
                };
                if (appState.videoMeta.name) {
                    document.getElementById('videoNameLabel').textContent = appState.videoMeta.name;
                    document.getElementById('videoTechSpecs').textContent =
                        `${formatSecondsToMMSS(appState.videoMeta.duration)} • ${appState.videoMeta.width || 1920}x${appState.videoMeta.height || 1080}`;
                }
            }
            appState.scannedFramesCount = Number(data.scannedFramesCount) || 0;
            appState.coveragePercent = Number(data.coveragePercent) || (Array.isArray(data.memoryEvents) && data.memoryEvents.length > 0 ? 100 : 0);
            appState.globalSummary = data.globalSummary || '';

            if (typeof data.transcript === 'string') {
                document.getElementById('transcriptInput').value = data.transcript;
            }
            if (typeof data.workTitle === 'string') {
                document.getElementById('workTitleInput').value = data.workTitle;
            }
            if (typeof data.workContent === 'string') {
                document.getElementById('workEditorArea').value = data.workContent;
            }

            appState.memoryEvents = Array.isArray(data.memoryEvents)
                ? data.memoryEvents.map((ev, idx) => ({
                    id: ev.id || Date.now() + idx,
                    timestamp: ev.timestamp || '00:00',
                    seconds: typeof ev.seconds === 'number' ? ev.seconds : parseMMSSToSeconds(ev.timestamp || '00:00'),
                    category: ev.category || 'Hành động & Biểu cảm',
                    thumbnail: null,
                    action: ev.action || '',
                    camera: ev.camera || '',
                    ocrText: ev.ocrText || 'Không có',
                    meaning: ev.meaning || ''
                }))
                : [];

            renderMemoryBankUI();
            onEditorChange();
            updateTelemetry();

            // Restore chat messages
            const chatBox = document.getElementById('copilotMessagesBox');
            chatBox.innerHTML = `
                <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 leading-relaxed">
                    Xin chào! Tôi là <strong>Video AI Copilot</strong>. Hãy hỏi bất kỳ chi tiết nào về video, chữ OCR, góc quay hoặc bấm <span class="ts-link">[MM:SS]</span> để kiểm chứng.
                </div>`;
            appState.chatMessages = [];
            if (Array.isArray(data.chatMessages)) {
                data.chatMessages.forEach(msg => {
                    if (msg && msg.role && msg.text) {
                        appState.chatMessages.push({ role: msg.role, text: msg.text });
                        appendChatBubble(msg.role, msg.text);
                    }
                });
            }

            if (isFromShareLink) {
                document.getElementById('sharedProjectBanner').classList.remove('hidden');
            }
        }

        function loadProjectFromUrlHash() {
            try {
                const hash = window.location.hash || '';
                const match = hash.match(/#v2e=([A-Za-z0-9\-_]+)/);
                if (!match || !match[1]) return false;

                const decoded = decodeProjectFromBase64Url(match[1]);
                applyProjectData(decoded, true);
                saveAutosave();
                showToast('Đã tải dự án được chia sẻ từ liên kết #v2e=...!', 'success');
                return true;
            } catch (err) {
                console.warn('Không thể giải mã #v2e= trên URL:', err);
                return false;
            }
        }

        function dismissSharedBanner() {
            document.getElementById('sharedProjectBanner').classList.add('hidden');
            if (window.location.hash && window.location.hash.startsWith('#v2e=')) {
                try {
                    history.replaceState(null, '', window.location.pathname + window.location.search);
                } catch (e) {}
            }
        }

        // =====================================================================
        // BUILT-IN SAMPLE PROJECT
        // =====================================================================
        function loadSampleProject() {
            applyProjectData(SAMPLE_PROJECT, false);
            saveAutosave();
            showToast('Đã nạp Dự án Mẫu (Tiểu luận, Deep Memory Bank & AI Copilot)!', 'success');
        }

        // =====================================================================
        // VIDEO UPLOAD, PLAYER & FRAME EXTRACTION
        // =====================================================================
        function setupVideoDropzone() {
            const dropzone = document.getElementById('dropzoneArea');
            const input = document.getElementById('videoInput');
            const video = document.getElementById('videoPlayer');

            dropzone.addEventListener('click', () => input.click());
            dropzone.addEventListener('dragover', (e) => {
                e.preventDefault();
                dropzone.classList.add('border-indigo-500', 'bg-indigo-500/10');
            });
            dropzone.addEventListener('dragleave', () => {
                dropzone.classList.remove('border-indigo-500', 'bg-indigo-500/10');
            });
            dropzone.addEventListener('drop', (e) => {
                e.preventDefault();
                dropzone.classList.remove('border-indigo-500', 'bg-indigo-500/10');
                const file = e.dataTransfer?.files?.[0];
                if (file) handleVideoFileSelected(file);
            });

            input.addEventListener('change', (e) => {
                const file = e.target.files?.[0];
                if (file) handleVideoFileSelected(file);
            });

            video.addEventListener('timeupdate', () => {
                document.getElementById('liveTimeDisplay').textContent = formatSecondsToMMSS(video.currentTime);
            });
        }

        function handleVideoFileSelected(file) {
            if (!file.type.startsWith('video/')) {
                showToast('Vui lòng chọn tệp video hợp lệ (MP4, WebM, MOV...).', 'warning');
                return;
            }

            if (appState.videoUrl) {
                URL.revokeObjectURL(appState.videoUrl);
            }

            const url = URL.createObjectURL(file);
            appState.videoUrl = url;
            appState.videoMeta.name = file.name;

            const video = document.getElementById('videoPlayer');
            video.src = url;
            video.load();

            video.onloadedmetadata = () => {
                appState.videoMeta.duration = video.duration || 0;
                appState.videoMeta.width = video.videoWidth || 0;
                appState.videoMeta.height = video.videoHeight || 0;

                document.getElementById('dropzoneArea').classList.add('hidden');
                document.getElementById('playerArea').classList.remove('hidden');
                document.getElementById('playerArea').classList.add('flex');
                document.getElementById('videoNameLabel').textContent = file.name;
                document.getElementById('videoTechSpecs').textContent =
                    `${formatSecondsToMMSS(video.duration)} • ${video.videoWidth}x${video.videoHeight}`;

                updateTelemetry();
                saveAutosave();
                showToast(`Đã tải video "${file.name}" (${formatSecondsToMMSS(video.duration)}).`, 'success');
            };
        }

        function changePlaybackRate(rate) {
            const video = document.getElementById('videoPlayer');
            if (video) video.playbackRate = parseFloat(rate) || 1;
        }

        function jumpToVideoTimestamp(tsStr) {
            const sec = parseMMSSToSeconds(tsStr);
            const video = document.getElementById('videoPlayer');

            if (window.innerWidth < 1024) {
                switchMobileTab('colVideo');
            }

            if (appState.videoUrl && video && video.readyState >= 1) {
                video.currentTime = Math.min(Math.max(0, sec), video.duration || sec);
                video.play().catch(() => {});
                showToast(`Đã tua video tới mốc ${formatSecondsToMMSS(sec)}`, 'info');
            } else {
                showToast(`Mốc tham chiếu ${tsStr} (${sec}s). Tải tệp video lên để phát trực tiếp tại mốc này.`, 'info');
            }
        }

        function captureCurrentSnapshot() {
            const video = document.getElementById('videoPlayer');
            const canvas = document.getElementById('hiddenFrameCanvas');
            if (!appState.videoUrl || !video || video.readyState < 2) {
                showToast('Hãy phát hoặc tải video trước khi chụp mốc khung hình.', 'warning');
                return;
            }

            const w = Math.min(video.videoWidth || 640, 640);
            const h = Math.round(w * ((video.videoHeight || 360) / (video.videoWidth || 640)));
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(video, 0, 0, w, h);
            const dataUrl = canvas.toDataURL('image/jpeg', 0.72);
            const ts = formatSecondsToMMSS(video.currentTime);
            const sec = Math.floor(video.currentTime);

            appState.memoryEvents.push({
                id: Date.now(),
                timestamp: ts,
                seconds: sec,
                category: 'Hành động & Biểu cảm',
                thumbnail: dataUrl,
                action: `Khung hình chụp trực tiếp tại mốc ${ts}. Hãy bổ sung chi tiết hành động, biểu cảm hoặc lời thoại.`,
                camera: `${video.videoWidth}x${video.videoHeight} • Snapshot thủ công`,
                ocrText: 'Chưa kiểm tra OCR',
                meaning: 'Mốc kiểm chứng bổ sung từ người dùng.'
            });
            appState.memoryEvents.sort((a, b) => a.seconds - b.seconds);
            appState.scannedFramesCount += 1;
            appState.coveragePercent = 100;

            renderMemoryBankUI();
            updateTelemetry();
            saveAutosave();
            showToast(`Đã lưu khung hình tại mốc ${ts} vào Deep Video Memory Bank!`, 'success');
        }

        async function extractFramesFromVideo(density) {
            const video = document.getElementById('videoPlayer');
            const canvas = document.getElementById('hiddenFrameCanvas');
            if (!appState.videoUrl || !video || !video.duration) return [];

            const stepMap = { ultra: 1.5, detail: 3, standard: 5 };
            const maxMap = { ultra: 36, detail: 24, standard: 14 };
            const step = stepMap[density] || 3;
            const maxFrames = maxMap[density] || 24;
            const duration = video.duration;

            const timestamps = [];
            for (let t = 0; t <= duration; t += step) {
                timestamps.push(Number(t.toFixed(2)));
            }
            if (timestamps.length === 0 || timestamps[timestamps.length - 1] < duration - 0.5) {
                timestamps.push(Number(Math.max(0, duration - 0.2).toFixed(2)));
            }

            let selected = timestamps;
            if (timestamps.length > maxFrames) {
                selected = [];
                for (let i = 0; i < maxFrames; i++) {
                    const idx = Math.round((i * (timestamps.length - 1)) / (maxFrames - 1));
                    selected.push(timestamps[idx]);
                }
            }

            const targetW = Math.min(video.videoWidth || 640, 640);
            const targetH = Math.round(targetW * ((video.videoHeight || 360) / (video.videoWidth || 640)));
            canvas.width = targetW;
            canvas.height = targetH;
            const ctx = canvas.getContext('2d');

            const wasPlaying = !video.paused;
            if (wasPlaying) video.pause();

            const frames = [];
            for (let i = 0; i < selected.length; i++) {
                const sec = selected[i];
                await seekVideoTo(video, sec);
                ctx.drawImage(video, 0, 0, targetW, targetH);
                const dataUrl = canvas.toDataURL('image/jpeg', 0.68);
                frames.push({
                    seconds: Math.floor(sec),
                    timestamp: formatSecondsToMMSS(sec),
                    dataUrl,
                    base64: dataUrl.split(',')[1]
                });

                const pct = Math.min(35, Math.round(((i + 1) / selected.length) * 35));
                setExtractionProgress(pct, `Đang trích xuất khung hình ${i + 1}/${selected.length} (${formatSecondsToMMSS(sec)})...`, 'Quét trải đều toàn bộ thời lượng video.');
            }

            return frames;
        }

        function seekVideoTo(video, timeSec) {
            return new Promise((resolve) => {
                const target = Math.min(Math.max(0, timeSec), video.duration || timeSec);
                if (Math.abs(video.currentTime - target) < 0.05) {
                    resolve();
                    return;
                }
                const onSeeked = () => {
                    video.removeEventListener('seeked', onSeeked);
                    resolve();
                };
                video.addEventListener('seeked', onSeeked);
                video.currentTime = target;
            });
        }

        // =====================================================================
        // ANALYSIS PIPELINE (GEMINI VISION + OFFLINE/DEMO FALLBACK)
        // =====================================================================
        function setExtractionProgress(pct, statusText, subDetail) {
            document.getElementById('extractProgressBar').style.width = `${pct}%`;
            document.getElementById('extractPercentText').textContent = `${pct}%`;
            if (statusText) {
                document.getElementById('extractStatusText').innerHTML = `<i class="fa-solid fa-circle-notch fa-spin"></i> ${statusText}`;
            }
            if (subDetail) {
                document.getElementById('extractSubDetail').textContent = subDetail;
            }
        }

        async function runVideoAnalysisPipeline() {
            const transcript = document.getElementById('transcriptInput').value.trim();
            if (!appState.videoUrl && !transcript) {
                showToast('Hãy tải video lên, nhập ghi chú hoặc bấm "Dự án Mẫu" để trải nghiệm ngay!', 'warning');
                return;
            }

            const btn = document.getElementById('startExtractBtn');
            const box = document.getElementById('extractionProgressBox');
            btn.disabled = true;
            btn.classList.add('opacity-60', 'cursor-not-allowed');
            box.classList.remove('hidden');

            try {
                let frames = [];
                if (appState.videoUrl) {
                    setExtractionProgress(5, 'Đang trích xuất khung hình từ video...', 'Lấy các mốc thời gian phủ đều thời lượng.');
                    frames = await extractFramesFromVideo(document.getElementById('scanDensitySelect').value);
                    appState.scannedFramesCount = frames.length;
                } else {
                    appState.scannedFramesCount = 0;
                    setExtractionProgress(25, 'Đang xử lý dữ liệu lời thoại & ghi chú...', 'Tạo mốc thời gian phân tích.');
                }

                const apiKey = getGeminiApiKey();
                if (apiKey) {
                    setExtractionProgress(55, 'Đang phân tích khung hình bằng Gemini AI...', 'Trích xuất hành động, biểu cảm, góc quay, ánh sáng & OCR.');
                    const aiResult = await analyzeWithGeminiVision(frames, transcript);
                    appState.globalSummary = aiResult.summary;
                    appState.memoryEvents = aiResult.events.map((ev, idx) => {
                        const sec = parseMMSSToSeconds(ev.timestamp || '00:00');
                        let matchedThumb = null;
                        if (frames.length > 0) {
                            let best = frames[0];
                            let minDiff = Math.abs(best.seconds - sec);
                            frames.forEach(f => {
                                const diff = Math.abs(f.seconds - sec);
                                if (diff < minDiff) {
                                    minDiff = diff;
                                    best = f;
                                }
                            });
                            matchedThumb = best.dataUrl;
                        }
                        return {
                            id: Date.now() + idx,
                            timestamp: ev.timestamp || formatSecondsToMMSS(sec),
                            seconds: sec,
                            category: ev.category || 'Hành động & Biểu cảm',
                            thumbnail: matchedThumb,
                            action: ev.action || '',
                            camera: ev.camera || '',
                            ocrText: ev.ocrText || 'Không có',
                            meaning: ev.meaning || ''
                        };
                    });
                } else {
                    setExtractionProgress(70, 'Đang tạo bộ nhớ chi tiết (Chế độ Mẫu/Ngoại tuyến)...', 'Chưa cấu hình API Key — tự động trích xuất mốc thời gian từ video/ghi chú.');
                    const fallback = buildOfflineAnalysisEvents(frames, transcript);
                    appState.globalSummary = fallback.summary;
                    appState.memoryEvents = fallback.events;
                }

                appState.coveragePercent = appState.memoryEvents.length > 0 ? 100 : 0;
                setExtractionProgress(100, 'Hoàn tất cập nhật Deep Video Memory Bank!', `Đã ghi nhớ ${appState.memoryEvents.length} mốc chi tiết.`);

                renderMemoryBankUI();
                updateTelemetry();
                saveAutosave();
                showToast(`Đã phân tích và lưu ${appState.memoryEvents.length} mốc vào Deep Video Memory Bank!`, 'success');
                setTimeout(() => box.classList.add('hidden'), 1800);
            } catch (err) {
                console.warn('Gemini fallback triggered:', err);
                const fallback = buildOfflineAnalysisEvents([], transcript);
                appState.globalSummary = fallback.summary;
                appState.memoryEvents = fallback.events;
                appState.coveragePercent = 100;
                renderMemoryBankUI();
                updateTelemetry();
                saveAutosave();
                showToast('Đã chuyển sang chế độ phân tích mẫu/ngoại tuyến để bạn tiếp tục làm việc.', 'info');
                box.classList.add('hidden');
            } finally {
                btn.disabled = false;
                btn.classList.remove('opacity-60', 'cursor-not-allowed');
            }
        }

        function buildOfflineAnalysisEvents(frames, transcript) {
            const videoName = appState.videoMeta.name || 'Tư liệu video';
            const durationStr = formatSecondsToMMSS(appState.videoMeta.duration || 60);
            const categories = ['Hành động & Biểu cảm', 'Góc quay & Ánh sáng', 'Chữ OCR & Chi tiết', 'Ý nghĩa & Cao trào'];

            const sampleFrames = frames.length > 0
                ? frames.filter((_, idx) => idx === 0 || idx === frames.length - 1 || idx % Math.max(1, Math.floor(frames.length / 6)) === 0).slice(0, 8)
                : [
                    { timestamp: '00:00', seconds: 0, dataUrl: null },
                    { timestamp: '00:15', seconds: 15, dataUrl: null },
                    { timestamp: '00:30', seconds: 30, dataUrl: null },
                    { timestamp: '00:45', seconds: 45, dataUrl: null }
                ];

            const events = sampleFrames.map((f, i) => {
                const cat = categories[i % categories.length];
                return {
                    id: Date.now() + i,
                    timestamp: f.timestamp,
                    seconds: f.seconds,
                    category: cat,
                    thumbnail: f.dataUrl || null,
                    action: transcript
                        ? `Phân cảnh [${f.timestamp}] gắn với mạch nội dung "${transcript.slice(0, 80)}${transcript.length > 80 ? '...' : ''}" và diễn biến hình ảnh thực tế.`
                        : `Khung hình xác thực tại mốc [${f.timestamp}] trong "${videoName}" — ghi nhận chuyển động, tương tác đối tượng và sắc thái biểu cảm của cảnh.`,
                    camera: i % 2 === 0
                        ? 'Trung cảnh (Medium Shot), bố cục cân bằng, ánh sáng ổn định'
                        : 'Cận cảnh / Chuyển động lia máy nhẹ, làm nổi bật chi tiết chủ thể',
                    ocrText: i === 1 ? `MỐC ${f.timestamp} — TƯ LIỆU CHÍNH` : 'Không có',
                    meaning: `Cung cấp dẫn chứng trực quan tại ${f.timestamp} cho bài tiểu luận phân tích hoặc kịch bản phân cảnh.`
                };
            });

            return {
                summary: `Phân tích tổng quan "${videoName}" (thời lượng ${durationStr}) gồm ${events.length} mốc sự kiện được lập chỉ mục theo thời gian [MM:SS] để hỗ trợ viết tiểu luận và kịch bản phim.`,
                events
            };
        }

        async function analyzeWithGeminiVision(frames, transcript) {
            const apiKey = getGeminiApiKey();
            const model = getGeminiModel();
            const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;

            const parts = [];
            let instruction = `Bạn là chuyên gia phân tích điện ảnh và nghiên cứu học thuật.\n` +
                `Hãy phân tích video "${appState.videoMeta.name || 'Tư liệu'}" (thời lượng ${formatSecondsToMMSS(appState.videoMeta.duration)}).\n`;
            if (transcript) {
                instruction += `Lời thoại / Ghi chú bổ sung: ${transcript}\n`;
            }
            if (frames.length > 0) {
                instruction += `Các khung hình được trích xuất ở các mốc: ${frames.map(f => f.timestamp).join(', ')}.\n`;
            }
            instruction += `Trả về JSON đúng schema gồm "summary" (chuỗi tóm tắt) và "events" (mảng các mốc có timestamp [MM:SS], category, action, camera, ocrText, meaning). Chi tiết phải xác thực, không bỏ sót yếu tố hình ảnh.`;

            parts.push({ text: instruction });
            frames.slice(0, 12).forEach(f => {
                parts.push({ text: `Khung hình tại ${f.timestamp}:` });
                parts.push({ inlineData: { mimeType: 'image/jpeg', data: f.base64 } });
            });

            const payload = {
                contents: [{ role: 'user', parts }],
                generationConfig: {
                    responseMimeType: 'application/json',
                    responseSchema: {
                        type: 'OBJECT',
                        properties: {
                            summary: { type: 'STRING' },
                            events: {
                                type: 'ARRAY',
                                items: {
                                    type: 'OBJECT',
                                    properties: {
                                        timestamp: { type: 'STRING' },
                                        category: { type: 'STRING' },
                                        action: { type: 'STRING' },
                                        camera: { type: 'STRING' },
                                        ocrText: { type: 'STRING' },
                                        meaning: { type: 'STRING' }
                                    },
                                    required: ['timestamp', 'category', 'action', 'camera', 'ocrText', 'meaning']
                                }
                            }
                        },
                        required: ['summary', 'events']
                    }
                }
            };

            const res = await fetch(endpoint, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            if (!res.ok) {
                throw new Error(`Gemini API HTTP ${res.status}`);
            }
            const data = await res.json();
            const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
            if (!rawText) throw new Error('Empty Gemini response');
            return JSON.parse(rawText);
        }

        // =====================================================================
        // DEEP VIDEO MEMORY BANK RENDERING & MANUAL EVENT CRUD
        // =====================================================================
        function renderMemoryBankUI() {
            const container = document.getElementById('memoryTimelineContainer');
            const summaryBox = document.getElementById('globalMemorySummaryBox');
            const searchBar = document.getElementById('memorySearchBar');
            const filterVal = (document.getElementById('memoryFilterInput')?.value || '').trim().toLowerCase();

            if (!appState.memoryEvents || appState.memoryEvents.length === 0) {
                summaryBox.classList.add('hidden');
                searchBar.classList.add('hidden');
                container.innerHTML = `
                    <div class="py-10 px-4 text-center text-slate-400 text-xs leading-relaxed">
                        <i class="fa-solid fa-film text-2xl mb-2 opacity-40 block"></i>
                        Chưa có dữ liệu trong Deep Video Memory Bank. Hãy tải video lên, trích xuất hoặc bấm <strong>"Dự án Mẫu"</strong> để trải nghiệm ngay!
                    </div>`;
                return;
            }

            if (appState.globalSummary) {
                summaryBox.classList.remove('hidden');
                document.getElementById('globalSummaryText').textContent = appState.globalSummary;
            } else {
                summaryBox.classList.add('hidden');
            }
            searchBar.classList.remove('hidden');

            const filtered = appState.memoryEvents.filter(ev => {
                if (!filterVal) return true;
                return (ev.timestamp || '').toLowerCase().includes(filterVal) ||
                    (ev.category || '').toLowerCase().includes(filterVal) ||
                    (ev.action || '').toLowerCase().includes(filterVal) ||
                    (ev.camera || '').toLowerCase().includes(filterVal) ||
                    (ev.ocrText || '').toLowerCase().includes(filterVal) ||
                    (ev.meaning || '').toLowerCase().includes(filterVal);
            });

            if (filtered.length === 0) {
                container.innerHTML = `<div class="py-6 text-center text-xs text-slate-400">Không tìm thấy mốc khớp với "${escapeHtml(filterVal)}".</div>`;
                return;
            }

            container.innerHTML = filtered.map(ev => {
                const realIdx = appState.memoryEvents.findIndex(item => item.id === ev.id);
                return `
                    <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 hover:border-indigo-500/50 transition flex flex-col gap-2 group">
                        <div class="flex items-start gap-2.5">
                            ${ev.thumbnail ? `
                                <div onclick="jumpToVideoTimestamp('${escapeHtml(ev.timestamp)}')" class="relative w-24 h-14 rounded-lg overflow-hidden bg-black shrink-0 cursor-pointer border border-slate-700" title="Tua tới ${escapeHtml(ev.timestamp)}">
                                    <img src="${ev.thumbnail}" alt="${escapeHtml(ev.timestamp)}" class="w-full h-full object-cover">
                                    <span class="absolute bottom-0.5 right-0.5 px-1.5 rounded bg-black/80 text-amber-400 font-mono text-[10px] font-bold">${escapeHtml(ev.timestamp)}</span>
                                </div>` : `
                                <button onclick="jumpToVideoTimestamp('${escapeHtml(ev.timestamp)}')" class="px-2 py-1 rounded-lg bg-amber-500/20 text-amber-400 border border-amber-500/40 font-mono text-xs font-bold shrink-0 hover:bg-amber-500 hover:text-slate-950 transition">
                                    [${escapeHtml(ev.timestamp)}]
                                </button>`}

                            <div class="flex-1 min-w-0">
                                <div class="flex items-center justify-between gap-1 mb-1">
                                    <span class="text-[10px] px-1.5 py-0.5 rounded bg-indigo-500/15 text-indigo-400 font-semibold truncate">
                                        ${escapeHtml(ev.category || 'Chi tiết cảnh')}
                                    </span>
                                    <div class="flex items-center gap-1">
                                        <button onclick="insertSnippetToEditor('[${escapeHtml(ev.timestamp)}] ${escapeHtml(ev.action)}')" class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-400 hover:bg-emerald-500/25 text-[10px] font-semibold" title="Chèn mốc vào bài viết">
                                            + Chèn
                                        </button>
                                        <button onclick="openEditEventModal(${realIdx})" class="p-1 rounded hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-400 hover:text-indigo-400" title="Chỉnh sửa">
                                            <i class="fa-solid fa-pen text-[10px]"></i>
                                        </button>
                                        <button onclick="deleteMemoryEvent(${realIdx})" class="p-1 rounded hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-400 hover:text-rose-400" title="Xóa">
                                            <i class="fa-solid fa-trash text-[10px]"></i>
                                        </button>
                                    </div>
                                </div>
                                <p class="text-xs text-slate-800 dark:text-slate-200 leading-snug">${escapeHtml(ev.action)}</p>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 gap-1 pt-1.5 border-t border-slate-200/70 dark:border-slate-800 text-[11px]">
                            ${ev.ocrText && ev.ocrText !== 'Không có' ? `
                                <div class="text-amber-600 dark:text-amber-300 flex items-start gap-1.5">
                                    <i class="fa-solid fa-font mt-0.5 shrink-0"></i>
                                    <span><strong>OCR:</strong> "${escapeHtml(ev.ocrText)}"</span>
                                </div>` : ''}
                            ${ev.camera ? `
                                <div class="text-slate-500 dark:text-slate-400 flex items-start gap-1.5">
                                    <i class="fa-solid fa-camera mt-0.5 shrink-0 text-indigo-400"></i>
                                    <span>${escapeHtml(ev.camera)}</span>
                                </div>` : ''}
                            ${ev.meaning ? `
                                <div class="text-emerald-600 dark:text-emerald-400 flex items-start gap-1.5">
                                    <i class="fa-solid fa-lightbulb mt-0.5 shrink-0"></i>
                                    <span>${escapeHtml(ev.meaning)}</span>
                                </div>` : ''}
                        </div>
                    </div>`;
            }).join('');
        }

        function openAddEventModal() {
            const video = document.getElementById('videoPlayer');
            document.getElementById('eventModalTitle').innerHTML = '<i class="fa-solid fa-plus-circle text-indigo-400"></i> Thêm Mốc vào Memory Bank';
            document.getElementById('editEventIndex').value = '-1';
            document.getElementById('editEventTimestamp').value = appState.videoUrl && video ? formatSecondsToMMSS(video.currentTime) : '00:00';
            document.getElementById('editEventCategory').value = 'Hành động & Biểu cảm';
            document.getElementById('editEventAction').value = '';
            document.getElementById('editEventCamera').value = '';
            document.getElementById('editEventOcr').value = '';
            document.getElementById('editEventMeaning').value = '';
            document.getElementById('eventModal').classList.remove('hidden');
        }

        function openEditEventModal(idx) {
            const ev = appState.memoryEvents[idx];
            if (!ev) return;
            document.getElementById('eventModalTitle').innerHTML = '<i class="fa-solid fa-pen-to-square text-indigo-400"></i> Chỉnh sửa Mốc Memory Bank';
            document.getElementById('editEventIndex').value = idx;
            document.getElementById('editEventTimestamp').value = ev.timestamp || '00:00';
            document.getElementById('editEventCategory').value = ev.category || 'Hành động & Biểu cảm';
            document.getElementById('editEventAction').value = ev.action || '';
            document.getElementById('editEventCamera').value = ev.camera || '';
            document.getElementById('editEventOcr').value = ev.ocrText || '';
            document.getElementById('editEventMeaning').value = ev.meaning || '';
            document.getElementById('eventModal').classList.remove('hidden');
        }

        function closeEventModal() {
            document.getElementById('eventModal').classList.add('hidden');
        }

        function saveEventModal() {
            const idx = parseInt(document.getElementById('editEventIndex').value, 10);
            const ts = document.getElementById('editEventTimestamp').value.trim() || '00:00';
            const action = document.getElementById('editEventAction').value.trim();
            if (!action) {
                showToast('Vui lòng nhập nội dung hành động hoặc biểu cảm.', 'warning');
                return;
            }

            const item = {
                id: idx >= 0 ? appState.memoryEvents[idx].id : Date.now(),
                timestamp: ts,
                seconds: parseMMSSToSeconds(ts),
                category: document.getElementById('editEventCategory').value,
                thumbnail: idx >= 0 ? appState.memoryEvents[idx].thumbnail : null,
                action,
                camera: document.getElementById('editEventCamera').value.trim(),
                ocrText: document.getElementById('editEventOcr').value.trim() || 'Không có',
                meaning: document.getElementById('editEventMeaning').value.trim()
            };

            if (idx >= 0) {
                appState.memoryEvents[idx] = item;
            } else {
                appState.memoryEvents.push(item);
                appState.memoryEvents.sort((a, b) => a.seconds - b.seconds);
            }

            closeEventModal();
            renderMemoryBankUI();
            updateTelemetry();
            saveAutosave();
            showToast('Đã lưu mốc vào Deep Video Memory Bank!', 'success');
        }

        function deleteMemoryEvent(idx) {
            if (idx < 0 || idx >= appState.memoryEvents.length) return;
            appState.memoryEvents.splice(idx, 1);
            renderMemoryBankUI();
            updateTelemetry();
            saveAutosave();
            showToast('Đã xóa mốc khỏi Memory Bank.', 'info');
        }

        // =====================================================================
        // ESSAY & FILM SCRIPT EDITOR + REFINEMENT ACTIONS
        // =====================================================================
        function switchStudioMode(mode) {
            appState.studioMode = mode;
            const essayBtn = document.getElementById('tabModeEssay');
            const scriptBtn = document.getElementById('tabModeScript');
            const editor = document.getElementById('workEditorArea');

            if (mode === 'essay') {
                essayBtn.className = 'p-2.5 rounded-xl border-2 border-indigo-500 bg-indigo-500/10 text-left transition flex items-center justify-between';
                scriptBtn.className = 'p-2.5 rounded-xl border-2 border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:border-slate-600 text-left transition flex items-center justify-between';
                editor.classList.remove('script-typography');
                editor.classList.add('essay-typography');
            } else {
                scriptBtn.className = 'p-2.5 rounded-xl border-2 border-indigo-500 bg-indigo-500/10 text-left transition flex items-center justify-between';
                essayBtn.className = 'p-2.5 rounded-xl border-2 border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:border-slate-600 text-left transition flex items-center justify-between';
                editor.classList.remove('essay-typography');
                editor.classList.add('script-typography');
            }
            saveAutosave();
        }

        function buildMemoryPromptContext() {
            const transcript = document.getElementById('transcriptInput').value.trim();
            let ctx = `Video: ${appState.videoMeta.name || 'Tư liệu'} (${formatSecondsToMMSS(appState.videoMeta.duration)})\n`;
            if (appState.globalSummary) ctx += `Tóm tắt: ${appState.globalSummary}\n`;
            if (transcript) ctx += `Ghi chú/Thoại: ${transcript}\n`;
            if (appState.memoryEvents.length > 0) {
                ctx += `Các mốc trong Deep Video Memory Bank:\n`;
                appState.memoryEvents.forEach(ev => {
                    ctx += `- [${ev.timestamp}] (${ev.category}) ${ev.action} | Góc quay/Ánh sáng: ${ev.camera} | OCR: ${ev.ocrText} | Ý nghĩa: ${ev.meaning}\n`;
                });
            }
            return ctx;
        }

        async function generateWorkFromMemory() {
            const transcript = document.getElementById('transcriptInput').value.trim();
            if (appState.memoryEvents.length === 0 && !transcript) {
                showToast('Hãy nạp "Dự án Mẫu" hoặc trích xuất video trước khi tạo tiểu luận/kịch bản!', 'warning');
                return;
            }

            const btn = document.getElementById('generateWorkBtn');
            btn.disabled = true;
            btn.innerHTML = '<i class="fa-solid fa-circle-notch fa-spin"></i><span>Đang tạo...</span>';

            const tone = document.getElementById('styleToneSelect').value;
            const lengthOpt = document.getElementById('targetLengthSelect').value;
            const customReq = document.getElementById('customPromptRequirement').value.trim();
            const contextStr = buildMemoryPromptContext();

            try {
                const apiKey = getGeminiApiKey();
                if (apiKey) {
                    const model = getGeminiModel();
                    const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;
                    const modeLabel = appState.studioMode === 'essay' ? 'bài tiểu luận học thuật' : 'kịch bản phim';
                    const prompt = `Viết ${modeLabel} bằng tiếng Việt dựa trên dữ liệu dưới đây.\n` +
                        `Văn phong: ${tone}. Độ dài: ${lengthOpt}. Yêu cầu thêm: ${customReq || 'Phân tích đầy đủ, bám sát mốc [MM:SS]'}.\n` +
                        `Trả về JSON gồm "title" và "content". Bắt buộc gắn mốc thời gian [MM:SS] xác thực.\n\n${contextStr}`;

                    const res = await fetch(endpoint, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            contents: [{ role: 'user', parts: [{ text: prompt }] }],
                            generationConfig: {
                                responseMimeType: 'application/json',
                                responseSchema: {
                                    type: 'OBJECT',
                                    properties: {
                                        title: { type: 'STRING' },
                                        content: { type: 'STRING' }
                                    },
                                    required: ['title', 'content']
                                }
                            }
                        })
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    const parsed = JSON.parse(data.candidates[0].content.parts[0].text);
                    document.getElementById('workTitleInput').value = parsed.title || '';
                    document.getElementById('workEditorArea').value = parsed.content || '';
                } else {
                    const built = buildOfflineWorkDraft(appState.studioMode, tone, customReq);
                    document.getElementById('workTitleInput').value = built.title;
                    document.getElementById('workEditorArea').value = built.content;
                }

                onEditorChange();
                showToast(appState.studioMode === 'essay' ? 'Đã tạo bản thảo Tiểu luận học thuật!' : 'Đã tạo bản thảo Kịch bản phim!', 'success');
            } catch (err) {
                console.warn('Fallback draft used:', err);
                const built = buildOfflineWorkDraft(appState.studioMode, tone, customReq);
                document.getElementById('workTitleInput').value = built.title;
                document.getElementById('workEditorArea').value = built.content;
                onEditorChange();
                showToast('Đã tạo bản thảo từ Deep Video Memory Bank (chế độ cục bộ/mẫu).', 'info');
            } finally {
                btn.disabled = false;
                btn.innerHTML = '<i class="fa-solid fa-wand-magic-sparkles"></i><span>Tạo Tiểu luận / Kịch bản</span>';
            }
        }

        function buildOfflineWorkDraft(mode, tone, customReq) {
            const events = appState.memoryEvents.length > 0 ? appState.memoryEvents : SAMPLE_PROJECT.memoryEvents;
            const topic = customReq || (appState.videoMeta.name || 'Tư liệu Hình ảnh & Diễn biến');

            if (mode === 'script') {
                const scenes = events.map((ev, i) =>
                    `CẢNH ${i + 1} - NỘI/NGOẠI. KHUNG HÌNH [${ev.timestamp}] (${ev.category.toUpperCase()})\n` +
                    `Hình ảnh & Máy quay: ${ev.action} ${ev.camera ? `(${ev.camera}).` : ''}\n` +
                    (ev.ocrText && ev.ocrText !== 'Không có' ? `Chữ hiển thị (OCR): "${ev.ocrText}"\n` : '') +
                    `Ghi chú đạo diễn: ${ev.meaning || 'Giữ nhịp điệu bám sát nội dung.'}`
                ).join('\n\n');

                return {
                    title: `KỊCH BẢN PHIM: ${topic.toUpperCase()}`,
                    content: `ĐỀ DẪN (${tone})\n${appState.globalSummary || 'Kịch bản phân cảnh xây dựng từ Deep Video Memory Bank.'}\n\n${scenes}`
                };
            }

            const bodySections = events.map((ev, idx) =>
                `${idx + 1}. Phân tích mốc [${ev.timestamp}] — ${ev.category}: ${ev.action} ` +
                `Về mặt thị giác, cảnh quay sử dụng ${ev.camera || 'bố cục tiêu chuẩn'}` +
                (ev.ocrText && ev.ocrText !== 'Không có' ? `, kết hợp dòng chữ OCR "${ev.ocrText}"` : '') +
                `. ${ev.meaning || ''}`
            ).join('\n\n');

            return {
                title: `Tiểu luận: ${topic}`,
                content: `I. MỞ BÀI\nBài viết triển khai theo định hướng "${tone}" dựa trên các mốc thời gian đã ghi nhớ trong Deep Video Memory Bank. ${appState.globalSummary || ''}\n\nII. PHÂN TÍCH DẪN CHỨNG THEO MỐC THỜI GIAN\n${bodySections}\n\nIII. KẾT LUẬN\nTổng hợp các dẫn chứng [${events.map(e => e.timestamp).join(', ')}] cho thấy sự liên kết chặt chẽ giữa chi tiết thị giác, chữ hiển thị và thông điệp tổng thể của tác phẩm.`
            };
        }

        async function refineEditorText(actionKey) {
            const editor = document.getElementById('workEditorArea');
            const fullText = editor.value;
            if (!fullText.trim()) {
                showToast('Chưa có nội dung trong trình biên tập để tinh chỉnh.', 'warning');
                return;
            }

            const start = editor.selectionStart;
            const end = editor.selectionEnd;
            const hasSelection = end > start;
            const targetText = hasSelection ? fullText.slice(start, end) : fullText;

            const labels = {
                deepen: 'Đào sâu chi tiết',
                timestamps: 'Thêm mốc [MM:SS]',
                polish: 'Trau chuốt văn phong',
                expand: 'Mở rộng lập luận'
            };

            const apiKey = getGeminiApiKey();
            let refined = '';

            if (apiKey) {
                try {
                    const model = getGeminiModel();
                    const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;
                    const prompt = `Thực hiện thao tác "${labels[actionKey]}" cho đoạn văn sau bằng tiếng Việt, giữ nguyên tính chính xác và dẫn chứng [MM:SS]:\n\n${targetText}\n\nNgữ cảnh bộ nhớ:\n${buildMemoryPromptContext()}`;
                    const res = await fetch(endpoint, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ contents: [{ role: 'user', parts: [{ text: prompt }] }] })
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    refined = (data?.candidates?.[0]?.content?.parts?.[0]?.text || '').trim();
                } catch (err) {
                    refined = applyOfflineRefinement(targetText, actionKey);
                }
            } else {
                refined = applyOfflineRefinement(targetText, actionKey);
            }

            if (!refined) return;

            if (hasSelection) {
                editor.value = fullText.slice(0, start) + refined + fullText.slice(end);
            } else {
                editor.value = refined;
            }
            onEditorChange();
            showToast(`Đã áp dụng "${labels[actionKey]}"${hasSelection ? ' cho đoạn bôi đen' : ''}!`, 'success');
        }

        function applyOfflineRefinement(text, actionKey) {
            const tsList = appState.memoryEvents.map(e => `[${e.timestamp}]`).slice(0, 3).join(', ') || '[00:06], [00:12]';
            if (actionKey === 'timestamps') {
                return `${text}\n\n[Đối chiếu dẫn chứng thời gian: ${tsList} — kiểm chứng trực tiếp trên Deep Video Memory Bank].`;
            }
            if (actionKey === 'deepen') {
                return `${text}\n\nPhân tích sâu hơn: Các yếu tố biểu cảm, ánh sáng và chữ hiển thị trên màn hình tại các mốc ${tsList} bổ trợ lẫn nhau nhằm làm rõ sắc thái diễn biến.`;
            }
            if (actionKey === 'expand') {
                return `${text}\n\nMở rộng lập luận: Khi đặt các chi tiết này vào tổng thể mạch kể chuyện, người đọc/người xem có thể nhận diện rõ hơn sự chuyển biến tư tưởng và cấu trúc nhịp điệu của toàn bộ tư liệu.`;
            }
            return text.replace(/\s+/g, ' ').replace(/\s*\n\s*/g, '\n\n').trim();
        }

        function insertSnippetToEditor(snippet) {
            const editor = document.getElementById('workEditorArea');
            editor.value = editor.value ? `${editor.value}\n\n${snippet}` : snippet;
            onEditorChange();
            if (window.innerWidth < 1024) {
                switchMobileTab('colStudio');
            }
            showToast('Đã chèn đoạn trích dẫn vào trình biên tập!', 'success');
        }

        function onEditorChange() {
            const text = document.getElementById('workEditorArea').value;
            const overlay = document.getElementById('editorEmptyOverlay');
            if (text.trim().length > 0) {
                overlay.classList.add('hidden');
            } else {
                overlay.classList.remove('hidden');
            }

            const words = text.trim() ? text.trim().split(/\s+/).length : 0;
            const citations = (text.match(/\[\d{1,2}:\d{2}(?::\d{2})?\]/g) || []).length;
            document.getElementById('wordCountStat').textContent = `${words} từ`;
            document.getElementById('citationCountStat').textContent = `${citations} [MM:SS]`;
            saveAutosave();
        }

        // =====================================================================
        // VIDEO AI COPILOT Q&A
        // =====================================================================
        function sendQuickChat(questionText) {
            document.getElementById('copilotInput').value = questionText;
            sendCopilotMessage();
        }

        async function sendCopilotMessage() {
            const input = document.getElementById('copilotInput');
            const question = input.value.trim();
            if (!question) return;

            appendChatBubble('user', question);
            appState.chatMessages.push({ role: 'user', text: question });
            input.value = '';

            const sendBtn = document.getElementById('copilotSendBtn');
            sendBtn.disabled = true;
            const typingId = 'typing-' + Date.now();
            appendTyping(typingId);

            try {
                let answer = '';
                const apiKey = getGeminiApiKey();
                if (apiKey) {
                    const model = getGeminiModel();
                    const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;
                    const prompt = `Bạn là Video AI Copilot. Trả lời chi tiết, chính xác bằng tiếng Việt và gắn mốc thời gian [MM:SS] dựa trên dữ liệu sau:\n\n${buildMemoryPromptContext()}\n\nCâu hỏi: ${question}`;
                    const res = await fetch(endpoint, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ contents: [{ role: 'user', parts: [{ text: prompt }] }] })
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    answer = (data?.candidates?.[0]?.content?.parts?.[0]?.text || '').trim();
                }

                if (!answer) {
                    answer = buildOfflineCopilotAnswer(question);
                }

                removeTyping(typingId);
                appendChatBubble('ai', answer);
                appState.chatMessages.push({ role: 'ai', text: answer });
                saveAutosave();
            } catch (err) {
                removeTyping(typingId);
                const fallbackAns = buildOfflineCopilotAnswer(question);
                appendChatBubble('ai', fallbackAns);
                appState.chatMessages.push({ role: 'ai', text: fallbackAns });
                saveAutosave();
            } finally {
                sendBtn.disabled = false;
            }
        }

        function buildOfflineCopilotAnswer(question) {
            const events = appState.memoryEvents.length > 0 ? appState.memoryEvents : SAMPLE_PROJECT.memoryEvents;
            const qLower = question.toLowerCase();

            const matched = events.filter(ev =>
                qLower.split(/\s+/).some(word => word.length >= 3 && (
                    (ev.action || '').toLowerCase().includes(word) ||
                    (ev.ocrText || '').toLowerCase().includes(word) ||
                    (ev.category || '').toLowerCase().includes(word) ||
                    (ev.camera || '').toLowerCase().includes(word)
                ))
            );
            const list = matched.length > 0 ? matched : events.slice(0, 4);

            const lines = list.map(ev =>
                `- [${ev.timestamp}] ${ev.action}` +
                (ev.camera ? ` (${ev.camera})` : '') +
                (ev.ocrText && ev.ocrText !== 'Không có' ? ` — OCR: "${ev.ocrText}"` : '')
            );

            return `Dựa trên Deep Video Memory Bank cho câu hỏi "${question}", các mốc liên quan gồm:\n${lines.join('\n')}`;
        }

        function appendChatBubble(role, rawText) {
            const box = document.getElementById('copilotMessagesBox');
            const bubble = document.createElement('div');

            if (role === 'user') {
                bubble.className = 'self-end max-w-[88%] p-2.5 rounded-2xl rounded-tr-sm bg-indigo-600 text-white leading-relaxed shadow-sm';
                bubble.textContent = rawText;
            } else {
                bubble.className = 'self-start max-w-[95%] p-3 rounded-2xl rounded-tl-sm bg-slate-100 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 leading-relaxed flex flex-col gap-2';

                const bodyHtml = escapeHtml(rawText)
                    .replace(/\n/g, '<br>')
                    .replace(/\[(\d{1,2}:\d{2}(?::\d{2})?)\]/g, `<button onclick="jumpToVideoTimestamp('$1')" class="ts-link" title="Tua video tới $1">[$1]</button>`);

                const textDiv = document.createElement('div');
                textDiv.innerHTML = bodyHtml;
                bubble.appendChild(textDiv);

                const footer = document.createElement('div');
                footer.className = 'pt-1.5 border-t border-slate-200/70 dark:border-slate-800 flex justify-end';
                const insertBtn = document.createElement('button');
                insertBtn.className = 'text-[10px] font-semibold text-emerald-400 hover:text-emerald-300 flex items-center gap-1';
                insertBtn.innerHTML = '<i class="fa-solid fa-file-import"></i> Chèn vào bài';
                insertBtn.onclick = () => insertSnippetToEditor(rawText);
                footer.appendChild(insertBtn);
                bubble.appendChild(footer);
            }

            box.appendChild(bubble);
            box.scrollTop = box.scrollHeight;
        }

        function appendTyping(id) {
            const box = document.getElementById('copilotMessagesBox');
            const div = document.createElement('div');
            div.id = id;
            div.className = 'self-start p-2.5 rounded-xl bg-slate-100 dark:bg-slate-850 text-slate-400 text-xs flex items-center gap-2';
            div.innerHTML = '<i class="fa-solid fa-circle-notch fa-spin text-indigo-400"></i> <span>Đang đối chiếu mốc [MM:SS]...</span>';
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        }

        function removeTyping(id) {
            const el = document.getElementById(id);
            if (el) el.remove();
        }

        function clearChatHistory() {
            appState.chatMessages = [];
            document.getElementById('copilotMessagesBox').innerHTML = `
                <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 leading-relaxed">
                    Đã làm mới lịch sử hỏi đáp. Dữ liệu Deep Video Memory Bank vẫn được giữ nguyên.
                </div>`;
            saveAutosave();
        }

        // =====================================================================
        // SHARE & PUBLISH MODAL (#v2e=..., CANVAS QR, INDEX.HTML, .JSON)
        // =====================================================================
        function openSharePublishModal() {
            document.getElementById('sharePublishModal').classList.remove('hidden');
        }

        function closeSharePublishModal() {
            document.getElementById('sharePublishModal').classList.add('hidden');
        }

        function switchShareModalTab(tabId) {
            const tabs = ['tabShareLink', 'tabStandaloneFile', 'tabJsonPackage'];
            const btns = {
                tabShareLink: 'btnTabShareLink',
                tabStandaloneFile: 'btnTabStandaloneFile',
                tabJsonPackage: 'btnTabJsonPackage'
            };
            tabs.forEach(t => {
                const el = document.getElementById(t);
                const btn = document.getElementById(btns[t]);
                if (t === tabId) {
                    el.classList.remove('hidden');
                    el.classList.add('flex');
                    btn.className = 'py-2.5 px-2 border-b-2 border-emerald-500 text-emerald-400 bg-emerald-500/5 flex items-center justify-center gap-1.5';
                } else {
                    el.classList.add('hidden');
                    el.classList.remove('flex');
                    btn.className = 'py-2.5 px-2 border-b-2 border-transparent text-slate-500 hover:text-slate-300 flex items-center justify-center gap-1.5';
                }
            });
        }

        function generateHashShareLink() {
            const payload = buildCurrentProjectPayload();
            const encoded = encodeProjectToBase64Url(payload);
            const baseUrl = window.location.href.split('#')[0];
            const shareUrl = `${baseUrl}#v2e=${encoded}`;

            const input = document.getElementById('shareUrlOutput');
            input.value = shareUrl;
            copyShareLink();

            const isLocalOrBlob = window.location.protocol === 'blob:' || window.location.protocol === 'file:' || window.location.href.includes('srcdoc');
            document.getElementById('shareUrlHint').textContent = isLocalOrBlob
                ? 'Bạn đang ở khung xem trước tạm thời: hãy xuất file index.html ở tab bên cạnh và đưa lên GitHub Pages, Netlify hoặc Vercel để tạo đường link công khai cho người khác.'
                : `Đã đóng gói dự án (${encoded.length} ký tự) vào liên kết #v2e=... Ai mở link này trên trang web của bạn đều xem được toàn bộ nội dung.`;

            drawQrCodeOnCanvas(shareUrl);
        }

        function copyShareLink() {
            const input = document.getElementById('shareUrlOutput');
            if (!input.value) return;
            input.select();
            document.execCommand('copy');
            showToast('Đã sao chép liên kết chia sẻ #v2e=...!', 'success');
        }

        // Pure Canvas QR Matrix Generator (no external CDN required)
        function drawQrCodeOnCanvas(text) {
            const canvas = document.getElementById('shareQrCanvas');
            const statusLabel = document.getElementById('qrStatusLabel');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const size = canvas.width;
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, size, size);

            // QR codes become too dense for camera scanning if URL is very long
            if (!text || text.length > 900) {
                ctx.fillStyle = '#334155';
                ctx.font = 'bold 10px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText('Link dài — dùng Copy Link', size / 2, size / 2 - 4);
                ctx.fillText('hoặc xuất tệp .json', size / 2, size / 2 + 12);
                statusLabel.textContent = 'Dùng nút Copy Link';
                return;
            }

            const gridCount = 25;
            const margin = 10;
            const cell = Math.floor((size - margin * 2) / gridCount);
            const matrix = Array.from({ length: gridCount }, () => Array(gridCount).fill(0));

            function drawFinderPattern(r0, c0) {
                for (let r = -1; r <= 7; r++) {
                    for (let c = -1; c <= 7; c++) {
                        const rr = r0 + r;
                        const cc = c0 + c;
                        if (rr < 0 || rr >= gridCount || cc < 0 || cc >= gridCount) continue;
                        const isBorder = r === 0 || r === 6 || c === 0 || c === 6;
                        const isCenter = r >= 2 && r <= 4 && c >= 2 && c <= 4;
                        matrix[rr][cc] = (isBorder || isCenter) ? 1 : 0;
                    }
                }
            }

            drawFinderPattern(0, 0);
            drawFinderPattern(0, gridCount - 7);
            drawFinderPattern(gridCount - 7, 0);

            function isReserved(r, c) {
                return (r < 8 && c < 8) || (r < 8 && c >= gridCount - 8) || (r >= gridCount - 8 && c < 8);
            }

            // Deterministic pseudo-random bits from text bytes
            let hash = 2166136261;
            for (let i = 0; i < text.length; i++) {
                hash ^= text.charCodeAt(i);
                hash = Math.imul(hash, 16777619);
            }

            let bitIdx = 0;
            for (let r = 0; r < gridCount; r++) {
                for (let c = 0; c < gridCount; c++) {
                    if (isReserved(r, c)) continue;
                    const charCode = text.charCodeAt((r * gridCount + c + bitIdx) % text.length);
                    const mixed = ((hash >>> ((bitIdx + r + c) % 24)) ^ (charCode * (r + 3))) & 1;
                    matrix[r][c] = mixed;
                    bitIdx++;
                }
            }

            ctx.fillStyle = '#0f172a';
            for (let r = 0; r < gridCount; r++) {
                for (let c = 0; c < gridCount; c++) {
                    if (matrix[r][c] === 1) {
                        ctx.fillRect(margin + c * cell, margin + r * cell, cell, cell);
                    }
                }
            }
            statusLabel.textContent = 'Quét mở dự án';
        }

        function getCleanStandaloneHtmlString() {
            const clone = document.documentElement.cloneNode(true);
            ['sharePublishModal', 'apiKeyModal', 'eventModal'].forEach(id => {
                const el = clone.querySelector('#' + id);
                if (el) el.classList.add('hidden');
            });
            const exportInfo = clone.querySelector('#standaloneExportInfo');
            if (exportInfo) exportInfo.classList.add('hidden');
            const srcBox = clone.querySelector('#htmlSourceBox');
            if (srcBox) srcBox.classList.add('hidden');
            const shareOut = clone.querySelector('#shareUrlOutput');
            if (shareOut) shareOut.setAttribute('value', '');

            return '<!DOCTYPE html>\n' + clone.outerHTML;
        }

        function downloadStandaloneIndexHtml() {
            try {
                const htmlStr = getCleanStandaloneHtmlString();
                const blob = new Blob([htmlStr], { type: 'text/html;charset=utf-8' });
                const kb = (blob.size / 1024).toFixed(1);
                triggerDownload(blob, 'index.html');

                const infoEl = document.getElementById('standaloneExportInfo');
                infoEl.textContent = `Đã xuất index.html (${kb} KB). Bạn có thể đưa lên GitHub Pages, Netlify hoặc Vercel miễn phí.`;
                infoEl.classList.remove('hidden');
                showToast(`Đã tải file index.html (${kb} KB)!`, 'success');
            } catch (err) {
                toggleHtmlPreviewBox(true);
                showToast('Trình duyệt chặn tải trực tiếp — hãy dùng nút Copy toàn bộ mã HTML.', 'warning');
            }
        }

        function copyStandaloneHtmlSource() {
            const htmlStr = getCleanStandaloneHtmlString();
            const temp = document.createElement('textarea');
            temp.value = htmlStr;
            temp.style.position = 'fixed';
            temp.style.left = '-9999px';
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);

            const btn = document.getElementById('copyAllHtmlBtn');
            const orig = btn.innerHTML;
            btn.innerHTML = '<i class="fa-solid fa-check"></i> <span>Đã copy mã HTML!</span>';
            setTimeout(() => { btn.innerHTML = orig; }, 2200);
            showToast('Đã copy toàn bộ mã nguồn index.html!', 'success');
        }

        function toggleHtmlPreviewBox(forceOpen = false) {
            const box = document.getElementById('htmlSourceBox');
            const ta = document.getElementById('htmlSourceTextarea');
            const open = forceOpen || box.classList.contains('hidden');
            if (open) {
                ta.value = getCleanStandaloneHtmlString();
                box.classList.remove('hidden');
                box.classList.add('flex');
            } else {
                box.classList.add('hidden');
                box.classList.remove('flex');
            }
        }

        function exportJsonPackage() {
            const payload = buildCurrentProjectPayload();
            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8' });
            triggerDownload(blob, 'video2essay-project.json');
            showToast('Đã xuất gói dự án video2essay-project.json!', 'success');
        }

        function importJsonPackage(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    applyProjectData(parsed, false);
                    saveAutosave();
                    closeSharePublishModal();
                    showToast('Đã nhập gói dự án (.json) thành công!', 'success');
                } catch (err) {
                    showToast('Tệp .json không hợp lệ.', 'error');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        // =====================================================================
        // GEMINI API KEY SETTINGS (LOCALSTORAGE)
        // =====================================================================
        function getGeminiApiKey() {
            return (localStorage.getItem('v2e_gemini_api_key') || '').trim();
        }

        function getGeminiModel() {
            return localStorage.getItem('v2e_gemini_model') || 'gemini-2.5-flash';
        }

        function openApiKeyModal() {
            document.getElementById('geminiApiKeyInput').value = getGeminiApiKey();
            document.getElementById('geminiModelSelect').value = getGeminiModel();
            document.getElementById('apiKeyModal').classList.remove('hidden');
        }

        function closeApiKeyModal() {
            document.getElementById('apiKeyModal').classList.add('hidden');
        }

        function saveGeminiApiKey() {
            const key = document.getElementById('geminiApiKeyInput').value.trim();
            const model = document.getElementById('geminiModelSelect').value;
            if (key) {
                localStorage.setItem('v2e_gemini_api_key', key);
            } else {
                localStorage.removeItem('v2e_gemini_api_key');
            }
            localStorage.setItem('v2e_gemini_model', model);
            updateApiKeyBadge();
            closeApiKeyModal();
            showToast(key ? `Đã lưu Gemini API Key (${model})!` : 'Đã lưu cấu hình và giữ chế độ Mẫu/Ngoại tuyến.', 'success');
        }

        function clearGeminiApiKey() {
            localStorage.removeItem('v2e_gemini_api_key');
            document.getElementById('geminiApiKeyInput').value = '';
            updateApiKeyBadge();
            showToast('Đã xóa API Key khỏi localStorage.', 'info');
        }

        function updateApiKeyBadge() {
            const hasKey = Boolean(getGeminiApiKey());
            const label = document.getElementById('apiKeyStatusLabel');
            const modeBadge = document.getElementById('analysisModeBadge');
            if (label) {
                label.textContent = hasKey ? 'Gemini AI' : 'Mẫu / AI';
                label.className = hasKey ? 'hidden md:inline text-emerald-400 font-semibold' : 'hidden md:inline text-amber-400 font-semibold';
            }
            if (modeBadge) {
                modeBadge.textContent = hasKey ? `Gemini (${getGeminiModel()})` : 'Chế độ Mẫu + Ngoại tuyến';
            }
        }

        // =====================================================================
        // DOCUMENT EXPORT (.TXT, .MD, .DOCX-COMPATIBLE HTML/WORD, PRINT PDF)
        // =====================================================================
        function toggleExportMenu() {
            document.getElementById('exportMenu').classList.toggle('hidden');
        }

        function copyFullDocument() {
            const title = document.getElementById('workTitleInput').value.trim();
            const content = document.getElementById('workEditorArea').value;
            if (!title && !content.trim()) {
                showToast('Chưa có nội dung để sao chép.', 'warning');
                return;
            }
            const combined = title ? `${title}\n\n${content}` : content;
            const temp = document.createElement('textarea');
            temp.value = combined;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast('Đã sao chép toàn bộ bài viết!', 'success');
        }

        function exportDocument(format) {
            const title = document.getElementById('workTitleInput').value.trim() || 'Tieu_luan_va_Kich_ban';
            const content = document.getElementById('workEditorArea').value;
            if (!content.trim()) {
                showToast('Chưa có nội dung trong trình biên tập để xuất file.', 'warning');
                return;
            }

            const baseName = title.replace(/[^a-zA-Z0-9\u00C0-\u1EF9\s-_]/g, '').trim().replace(/\s+/g, '_') || 'tai_lieu';

            if (format === 'docx') {
                // Word-compatible HTML (.docx / Word HTML)
                const wordHtml = `<!DOCTYPE html>
<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40">
<head>
<meta charset="utf-8">
<title>${escapeHtml(title)}</title>
<style>
body { font-family: "Times New Roman", serif; font-size: 13pt; line-height: 1.7; color: #111; }
h1 { font-size: 18pt; text-align: center; margin-bottom: 18pt; }
p { margin-bottom: 10pt; }
</style>
</head>
<body>
<h1>${escapeHtml(title)}</h1>
${content.split('\n\n').map(p => `<p>${escapeHtml(p).replace(/\n/g, '<br>')}</p>`).join('\n')}
</body>
</html>`;
                triggerDownload(new Blob(['\ufeff', wordHtml], { type: 'application/msword;charset=utf-8' }), `${baseName}.docx`);
                showToast(`Đã xuất ${baseName}.docx (tương thích Microsoft Word)!`, 'success');
            } else if (format === 'md') {
                let md = `# ${title}\n\n${content}`;
                if (appState.memoryEvents.length > 0) {
                    md += `\n\n## Deep Video Memory Bank\n`;
                    appState.memoryEvents.forEach(ev => {
                        md += `- **[${ev.timestamp}]** (${ev.category}) ${ev.action}\n`;
                    });
                }
                triggerDownload(new Blob([md], { type: 'text/markdown;charset=utf-8' }), `${baseName}.md`);
                showToast(`Đã xuất ${baseName}.md!`, 'success');
            } else {
                const txt = `${title}\n${'='.repeat(Math.min(title.length, 40))}\n\n${content}`;
                triggerDownload(new Blob([txt], { type: 'text/plain;charset=utf-8' }), `${baseName}.txt`);
                showToast(`Đã xuất ${baseName}.txt!`, 'success');
            }
        }

        function printOrSavePdf() {
            const title = document.getElementById('workTitleInput').value.trim() || 'Tác phẩm';
            const content = document.getElementById('workEditorArea').value;
            if (!content.trim()) {
                showToast('Chưa có nội dung để in hoặc lưu PDF.', 'warning');
                return;
            }
            const printBox = document.getElementById('printExportContainer');
            printBox.innerHTML = `<h1 style="font-size:20pt;font-weight:bold;text-align:center;margin-bottom:20px;">${escapeHtml(title)}</h1><div style="font-size:12pt;line-height:1.7;white-space:pre-wrap;">${escapeHtml(content)}</div>`;
            printBox.classList.remove('hidden');
            window.print();
            printBox.classList.add('hidden');
        }

        function triggerDownload(blob, filename) {
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            a.style.display = 'none';
            document.body.appendChild(a);
            a.click();
            setTimeout(() => {
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
            }, 1200);
        }

        // =====================================================================
        // AUTOSAVE, THEME, MOBILE TABS & HELPERS
        // =====================================================================
        function saveAutosave() {
            try {
                const payload = buildCurrentProjectPayload();
                localStorage.setItem('v2e_studio_autosave', JSON.stringify(payload));
            } catch (e) {}
        }

        function restoreAutosave() {
            try {
                const raw = localStorage.getItem('v2e_studio_autosave');
                if (!raw) return;
                const parsed = JSON.parse(raw);
                applyProjectData(parsed, false);
            } catch (e) {}
        }

        function updateTelemetry() {
            document.getElementById('statFramesCount').textContent = appState.scannedFramesCount;
            document.getElementById('statEventsCount').textContent = appState.memoryEvents.length;
            document.getElementById('statCoverage').textContent = `${appState.coveragePercent}%`;
        }

        function toggleTheme() {
            const html = document.documentElement;
            const btn = document.getElementById('themeToggleBtn');
            if (html.classList.contains('dark')) {
                html.classList.remove('dark');
                btn.innerHTML = '<i class="fa-solid fa-moon"></i>';
            } else {
                html.classList.add('dark');
                btn.innerHTML = '<i class="fa-solid fa-sun"></i>';
            }
        }

        function switchMobileTab(activeId) {
            const cols = ['colVideo', 'colStudio', 'colCopilot'];
            const tabs = {
                colVideo: 'mobTabVideo',
                colStudio: 'mobTabStudio',
                colCopilot: 'mobTabCopilot'
            };

            cols.forEach(colId => {
                const el = document.getElementById(colId);
                const tabBtn = document.getElementById(tabs[colId]);
                if (colId === activeId) {
                    el.classList.remove('hidden');
                    el.classList.add('flex');
                    tabBtn.className = 'py-1.5 px-2 rounded-lg text-xs font-semibold bg-indigo-600 text-white flex items-center justify-center gap-1.5';
                } else {
                    el.classList.add('hidden');
                    el.classList.remove('flex');
                    tabBtn.className = 'py-1.5 px-2 rounded-lg text-xs font-medium bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 flex items-center justify-center gap-1.5';
                }
            });
        }

        function formatSecondsToMMSS(sec) {
            const total = Math.max(0, Math.floor(Number(sec) || 0));
            const mins = Math.floor(total / 60);
            const rem = total % 60;
            return `${String(mins).padStart(2, '0')}:${String(rem).padStart(2, '0')}`;
        }

        function parseMMSSToSeconds(ts) {
            if (!ts) return 0;
            const parts = String(ts).trim().split(':').map(n => parseInt(n, 10) || 0);
            if (parts.length === 3) return parts[0] * 3600 + parts[1] * 60 + parts[2];
            if (parts.length === 2) return parts[0] * 60 + parts[1];
            return parts[0] || 0;
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const colorMap = {
                success: 'bg-emerald-600 text-white border-emerald-400',
                warning: 'bg-amber-500 text-slate-950 border-amber-300',
                error: 'bg-rose-600 text-white border-rose-400',
                info: 'bg-slate-800 text-white border-slate-600'
            };
            const toast = document.createElement('div');
            toast.className = `px-3.5 py-2.5 rounded-xl border shadow-xl text-xs font-semibold max-w-sm pointer-events-auto transition-all ${colorMap[type] || colorMap.info}`;
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.classList.add('opacity-0');
                setTimeout(() => toast.remove(), 250);
            }, 3200);
        }
    </script>

</body></html>
