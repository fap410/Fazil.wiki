data-page-action-param-classname = [page/function/Classname]
data-page-event-onpagedata = "getClassName"

function getClassName(input){

if(input == "X"{
return 'classname'
}
//impnot

//you should mention external server and hostname in mashup security 
//data should be displayed in the harness 
//data from mashup

function getData(){
pega.web.api.doAction("PegaGadget","getGadgetData","pyWorkPage.pyID",{"callback":getGdata});
}
function getGData(){

s = document.getElementByID("caseid")
s.value = response;

}

//set

function getData(){
s = document.getElementByID("caseid")
pega.web.api.doAction("PegaGadget","getGadgetData","pyWorkPage.pyID",s.value);
}
