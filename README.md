
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Visor local CDA</title>
<style>
:root{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;color:#202938;background:#f3f5f8}
*{box-sizing:border-box}body{margin:0}.app{max-width:1100px;margin:0 auto;padding:24px}
header{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:20px}
h1{font-size:1.55rem;margin:0} .sub{color:#5b6573;margin:.35rem 0 0}
.panel,.report{background:#fff;border:1px solid #dce2ea;border-radius:14px;padding:20px;margin:14px 0}
.toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
button,.filelabel{border:0;border-radius:9px;padding:10px 15px;background:#2457a7;color:white;font-weight:600;cursor:pointer}
button.secondary{background:#e8edf5;color:#26364b}
input[type=file]{display:none}.hint{font-size:.9rem;color:#596579;line-height:1.5}
.status{margin-top:10px;color:#44536a;font-size:.9rem}
.notice{background:#fff8e7;border:1px solid #f0dfb2;border-radius:10px;padding:12px 14px;font-size:.88rem;color:#604b1b}
.report{display:none;padding:32px}.report h2{margin:0 0 5px;font-size:1.45rem}.report h3{font-size:1.08rem;margin:26px 0 10px;padding-bottom:7px;border-bottom:1px solid #dfe5ed}
.meta{color:#596579;font-size:.9rem;margin-bottom:20px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
.datum{background:#f6f8fb;border-radius:8px;padding:10px}.datum b{display:block;font-size:.75rem;text-transform:uppercase;color:#657187;margin-bottom:4px}
.section{line-height:1.55;overflow-wrap:anywhere}.section p{margin:.5rem 0}.section table{border-collapse:collapse;width:100%;margin:10px 0;font-size:.9rem}.section td,.section th{border:1px solid #d9e0e9;padding:7px;text-align:left}.section ul,.section ol{padding-left:24px}
.empty{color:#6b7482;font-style:italic}.footer{color:#657187;font-size:.8rem;margin-top:28px;border-top:1px solid #e1e6ed;padding-top:12px}
@media print{body{background:white}.app{max-width:none;padding:0}.panel,header,.notice{display:none!important}.report{display:block!important;border:0;padding:0;margin:0}.report h3{break-after:avoid}.section{break-inside:auto}}
</style>
</head>
<body>
<div class="app">
<header><div><h1>Visor local de documentos CDA</h1><p class="sub">Visualización de historias clínicas XML en este dispositivo</p></div><button class="secondary" onclick="window.print()">Imprimir / Guardar PDF</button></header>
<div class="notice"><b>Privacidad:</b> el archivo se procesa en tu navegador. Esta página no contiene conexiones ni envía el documento a Internet. Utiliza únicamente archivos que estés autorizado a consultar. Para uso clínico real, valida la interpretación con el sistema y los profesionales responsables.</div>
<div class="panel">
<div class="toolbar">
<label class="filelabel" for="file">Seleccionar archivo CDA (.xml)</label>
<input id="file" type="file" accept=".xml,.cda,text/xml,application/xml">
<button id="clear" class="secondary" type="button">Limpiar</button>
</div>
<div class="hint">Selecciona un documento CDA XML. El visor muestra la cabecera y las secciones narrativas que encuentre. No modifica el archivo original.</div>
<div id="status" class="status" aria-live="polite">Esperando un archivo…</div>
</div>
<main id="report" class="report">
<h2 id="docTitle">Informe clínico</h2><div id="docMeta" class="meta"></div>
<div id="metadata" class="grid"></div>
<div id="sections"></div>
<div class="footer">Vista generada localmente a partir del contenido CDA. La ausencia de una sección no implica que el dato clínico sea negativo o inexistente.</div>
</main>
</div>
<script>
const $=id=>document.getElementById(id);
const ns='urn:hl7-org:v3';
function first(el, path){return el ? el.getElementsByTagNameNS(ns,path)[0] || null : null}
function txt(el){return el ? (el.textContent||'').trim() : ''}
function attr(el,name){return el?.getAttribute(name)||''}
function dateVal(v){
 if(!v)return '';
 if(/^\d{8}$/.test(v)) return v.slice(6,8)+'/'+v.slice(4,6)+'/'+v.slice(0,4);
 if(/^\d{4}$/.test(v))return v;
 return v;
}
function nameText(el){
 if(!el)return '';
 const parts=[];
 for(const n of [...el.children]){
   const t=txt(n); if(t)parts.push(t);
 }
 return parts.join(' ');
}
function addDatum(label,value){
 const d=document.createElement('div');d.className='datum';
 const b=document.createElement('b');b.textContent=label;
 const s=document.createElement('span');s.textContent=value||'No indicado';
 d.append(b,s);$('metadata').append(d);
}
function renderNarrative(node,parent){
 for(const child of [...node.children]){
   const tag=child.localName.toLowerCase();
   let out;
   if(tag==='paragraph'||tag==='p') out=document.createElement('p');
   else if(tag==='list') out=document.createElement(attr(child,'listType')==='ordered'?'ol':'ul');
   else if(tag==='item') out=document.createElement('li');
   else if(tag==='table') out=document.createElement('table');
   else if(tag==='thead') out=document.createElement('thead');
   else if(tag==='tbody') out=document.createElement('tbody');
   else if(tag==='tr') out=document.createElement('tr');
   else if(tag==='th'||tag==='td') out=document.createElement(tag);
   else if(tag==='content'||tag==='caption') out=document.createElement(tag==='caption'?'strong':'span');
   else if(tag==='br') out=document.createElement('br');
   else if(tag==='link') out=document.createElement('span');
   else out=document.createElement('div');
   const style=attr(child,'styleCode');
   if(style==='Bold')out.style.fontWeight='700';
   if(style==='Italics')out.style.fontStyle='italic';
   if(style==='Underline')out.style.textDecoration='underline';
   if(tag==='content' && attr(child,'revised')==='true')out.style.background='#fff2b8';
   if(tag==='br'){parent.append(out);continue;}
   renderNarrative(child,out);
   if(!child.children.length){out.textContent=txt(child);}
   parent.append(out);
 }
}
function loadXML(xml){
 const parser=new DOMParser(),doc=parser.parseFromString(xml,'application/xml');
 if(doc.querySelector('parsererror')) throw new Error('El archivo no es XML válido o contiene errores de sintaxis.');
 const root=doc.documentElement;
 if(root.localName!=='ClinicalDocument') throw new Error('El XML no parece ser un documento CDA: no se encontró ClinicalDocument como elemento raíz.');
 $('metadata').replaceChildren();$('sections').replaceChildren();
 const title=txt(first(root,'title'))||'Informe clínico CDA';
 $('docTitle').textContent=title;
 const eff=first(root,'effectiveTime');
 const date=dateVal(attr(eff,'value'));
 const patient=first(root,'patient');
 const patientName=nameText(first(patient,'name'));
 const birth=first(patient,'birthTime');
 const gender=first(patient,'administrativeGenderCode');
 const patientId=first(root,'id');
 const docId=attr(patientId,'extension')||attr(patientId,'root');
 const author=first(root,'assignedAuthor');
 const authorName=nameText(first(author,'name'))||nameText(first(author,'assignedPerson'));
 const cust=first(root,'representedCustodianOrganization');
 const org=txt(first(cust,'name'));
 $('docMeta').textContent=[date?'Fecha del documento: '+date:'',org?'Centro: '+org:''].filter(Boolean).join(' · ');
 addDatum('Paciente',patientName);
 addDatum('Fecha de nacimiento',dateVal(attr(birth,'value')));
 addDatum('Sexo',attr(gender,'displayName')||attr(gender,'code'));
 addDatum('Identificador del documento',docId);
 addDatum('Profesional autor',authorName);
 addDatum('Centro custodio',org);
 const body=first(root,'structuredBody');
 if(body){
   const secs=[...body.getElementsByTagNameNS(ns,'section')];
   secs.forEach((sec,i)=>{
     const h=document.createElement('h3');
     h.textContent=txt(first(sec,'title'))||'Sección clínica '+(i+1);
     $('sections').append(h);
     const content=document.createElement('div');content.className='section';
     const textNode=first(sec,'text');
     if(textNode){renderNarrative(textNode,content);if(!content.textContent.trim())content.innerHTML='';}
     if(!content.textContent.trim()&&!content.children.length){const p=document.createElement('p');p.className='empty';p.textContent='Esta sección no contiene texto narrativo visible. Puede contener datos codificados o estructurados.';content.append(p);}
     $('sections').append(content);
   });
   if(!secs.length){$('sections').textContent='El documento tiene cuerpo estructurado, pero no se encontraron secciones CDA estándar.';}
 } else {
   const bodyText=first(root,'text');
   const p=document.createElement('p');p.className='empty';
   p.textContent=bodyText?txt(bodyText):'No se encontró un cuerpo clínico estructurado. Puede tratarse de un CDA con cuerpo no estructurado o de una variante.';
   $('sections').append(p);
 }
 $('report').style.display='block';
 $('status').textContent='Documento cargado correctamente. Secciones encontradas: '+(body?[...body.getElementsByTagNameNS(ns,'section')].length:0)+'.';
}
$('file').addEventListener('change',async e=>{
 const f=e.target.files?.[0];if(!f)return;
 $('status').textContent='Leyendo archivo…';
 try{loadXML(await f.text());}catch(err){$('report').style.display='none';$('status').textContent='No se pudo abrir el documento: '+err.message;}
});
$('clear').addEventListener('click',()=>{$('file').value='';$('report').style.display='none';$('metadata').replaceChildren();$('sections').replaceChildren();$('status').textContent='Esperando un archivo…';});
</script>
</body>
</html>


