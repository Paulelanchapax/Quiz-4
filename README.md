# Quiz-4
# Quiz-4

SECCION I

1.¿Qu´e valor imprime el siguiente c´odigo?

a

2.¿Qu´e valor imprime el siguiente c´odigo?

a

3¿Qu´e valor imprime el siguiente c´odigo?

c

4.Dado el siguiente c´odigo, ¿qu´e representa *ptr?

a

5.¿Cu´al es la diferencia entre llamar una funci´on con referencia vs. con puntero?

d

6.¿Qu´e imprime el siguiente c´odigo?

b

SECCION II


#include <iostream>
using namespace std;

    void mostrarEstado(string nombre, int hp, int maxHP){
     
     cout<<nombre<<"-HP : "<<hp<<" / "<<maxHP<< endl;
        
        
        
        
    }
    
     void recibirDanio (int& hp, int danio){
        
        hp=hp-danio;
        
        if (hp<=0){ hp=0;} else{ cout<< " recibe "<<danio<<" de danio "<<endl;};
    
    }
    
   
    
    void curar(int& hp, int cantidad, int maxHP){
        
         hp=hp+cantidad;
        
        if(hp>=100){maxHP=100;} else {cout<< " se cura "<<cantidad<<" de puntos "<<endl; };
        
    }


int main (){
    
    string nombre = "Arthas";
    
    
    
    int hp = 100;
    
    int maxHP = 100;
    
    cout<<"===Estado del Heroej==="<< endl;
    
    mostrarEstado (nombre, hp , maxHP ) ;
    
    recibirDanio (hp,30);
    
    mostrarEstado (nombre, hp , maxHP ) ;
    
    recibirDanio (hp,50);
    
    mostrarEstado (nombre, hp , maxHP ) ;
    
    curar(hp, 40, maxHP);
    
    mostrarEstado (nombre, hp , maxHP ) ;
    
    recibirDanio (hp,80);
    
    mostrarEstado (nombre, hp , maxHP ) ;
    
    return 0;
}
