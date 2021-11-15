Welcome to the Nandraki.js wiki!

       [Alfa documentação 1.3.8 ultima versão ante do hard rest do codigo]

Verficar Version

	Nandraki.version();
	
	
Criar obj com Class Nandraki
	
	
	// constructor(obj,id,txt,grav,vel,mas) 
	
	const parede_1 = new  Nandraki("parede","parede1","",0,0,0);
	
	//create_obj(obj,id,width,height,top,left,debug)
	
	Nandraki.create_obj(parede_1.obj,parede_1.id,"100px","500px","50px","900px",true);
	
	// UI sistem
	
	const txt = new Nandraki("h6","text","Pontos:");
	Nandraki.create_ui(txt.obj,txt.id,"0px","0px","0px","50px",debug);
	ui_ponto = document.getElementById(txt.id);

	const txt_pontos = new Nandraki("h6","pontos","0");
	Nandraki.create_ui(txt_pontos.obj,txt_pontos.id,"0px","0px","0px","90px",true);
	pontos=100;
	
	///create_box(obj,id,width,height,top,left,debug)
	
	Nandraki.create_box(player,"player_box_body","10px","30px","0px","10px",true);
	Nandraki.create_box(player,"player_box_head","10px","15px","0px","20px",true);

Detectar colisão Nandraki.js
    

    const chao = new  Nandraki("div","chao","");
    Nandraki.create_obj(chao.obj,chao.id,"1500px","100px","550px","5px");	
   
    const item = new  Nandraki("div","power","");
    Nandraki.create_obj(item.obj,item.id,"1500px","100px","550px","5px");
    
    
    
    //game.coord(chao.id) = getBoundingClientRect() -> local do obj
    chaolocal=game.coord(chao.obj);
    powerlocal=game.coord(item.obj);
    

    // check_item_in_chao = true ou false dentro do update	
    check_item_in_chao = game.colidir(chaolocal, powerlocal);
    
     if(check_item_in_chao == true){
	    game.print("check true");
	}
    

Start game

	     myjogo = {
		 start : function(){

		   const txt = new Nandraki("h1","text","Ola mundo!");
		   Nandraki.create_ui(txt.obj,txt.id,"0px","100px","50px","50px");

		   const txt2 = new Nandraki("h1","text",1+1);
		   Nandraki.create_ui(txt2.obj,txt2.id,"0px","100px","50px","100px");

		 },	
	       }

	     fps=60;	
	     game.update(myjogo.start,fps);  
	

Criar canvas

	game.canvas_start(id,width,height);
	
Canvas Text 
	
	 game.canvas_text(text,font,cor,x,y);	
	
Canvas Arc
	
	 game.canvas_arc(x,y,font,b,p);

Criar barra de life 
	
	
	//constructor(obj,id,txt) 
	
	const lifebarra = new  Nandraki("barra","life","");
	
	//create_obj(obj,id,width,height,top,left)
	Nandraki.create_obj(lifebarra.obj,lifebarra.id,"100px","5px","15px","10px");

	lifebarra.obj.style.background = "red";
	const lifebarra2 = new  Nandraki("barra2","life2","");
	Nandraki.create_obj(lifebarra2.obj,lifebarra2.id,"100px","5px","15px","10px");

Game Print

	game.print("ola mundo"); 
	

Variavel de vertor{}

	
	game.variavel("test","ok");
	game.print(variavel.test); //show = ok
	
	
Simples gravidade div dom

		// old version 1.2.6
		
		chao = document.getElementById("chao");
		item = document.getElementById("power");
		topAtual2 = parseInt(item.style.top, 10);
		leftAtual2 =  parseInt(item.style.left, 10);
		gravidade2=10;
		velocidade2=10;

		chaolocal=game.coord(chao);
		powerlocal=game.coord(item);
		check_item_in_chao=  game.colidir(chaolocal, powerlocal);
		
		if(check_item_in_chao==true ){	

			item.style.top = (topAtual2 + gravidade2 ) + 'px';

		}else{

			gravidade2 += velocidade2;
			item.style.top = (topAtual2 + gravidade2) + 'px';

		}
	
		
		// version 1.3.7
		
		const item1 = new  Nandraki("div","power1","test",0,5.5,10);
		Nandraki.create_obj(item1.id,"30px","50px","50px","150px",true);
		
		localbloco=game.coord(bloco);
		
		check_item1_in_chao   =    game.colidir(localbloco,chaolocal);
		if(check_item1_in_chao==true){	
		  
		  item1.gravidade=item1.gravidade;     		
		
		   }else{
	
        	  item1.gravidade+=item1.velocidade;
	   	  game.force_obj(item1.id,0,item1.gravidade,false);
		  
		  }
		
		

Click Mouse

		function click(){

		 game.print("click");
		}
		game.click_start("id do obj",click);


Move Mouse

		game.move_mouse(id do obj);


Touch Move

	game.touch_move("id do obj");


Touch start e and


	function click(){
	
	 game.print("touch start ative");
	
	}
	game.touch_end("id do obj",click); 
	// or 
	game.touch_start("id do obj",click);


Add obj dentro de outro obj 
	
	game.obj_in_obj(id do obj1,id do obj2);
	
Set Text 

         game.set_text(id do obj,"texto");
	 game.set_text(id do obj,1+1);
	
Teclado log keydown keyup

	 game.log_key;
	 game.log_down(logKey1);
	 function logKey1(e) {
		   if( e.code == "KeyS") {
			game.print("Test log key down ok!");
			}
	  }
	game.log_up(logKey2);	
	function logKey2(e) {
			if( e.code == "KeyS") {
				game.print("Test log key up ok!");
			}
	}
	
	
Scale X
     
       game.scaleX("id player ou obj","-1");
	
Random Math 
	
	 random_m(max,min,variante);
	
Random Math floor
	
	random_mf(max,min,variante);

 Opacity
	
	opacity(id,value);
	
	
 kill_free 
	
	
	  kill_free(id);
	 
	


som_play  

	game.som_play(id,path som);
	


touchpad virtual
	  
	html{
		<div id="joy">
		</div>
	}
	game.touchpad(id joy ,set left,set top);


Create sprite
    
    //create_sprite(id,img,width,height,left,top)
    
    Nandraki.create_sprite("player","player.png",64,64,32,50);
   
 
img frame
      
     //img_frame(img_id,width,height,math frame,start frame,end frame,rest frame)
 
    anim="run";
    
    if(anim=="run"){

		game.img_frame("img_player",64,64,6,frame++,13,10);
	 	if(frame==15)frame=10

	}

