# promedio-de-5-calificaciones
un codigo para scar 5 clificaciones de materias
programacion c++
#iclude <iostream>
using namespace std;
int maint()
{
float mat,epa,cien,soc,art;
float prom;
cout<<"calificacion de matematicas:";
  cin>>mat;
  cout<<"calificacion de español:";
  cin>>esp;
  cout<<"calificacion de ciencias:";
  cin>>cien;
  cout<<"calificacion de sociales:";
  cin>>soc;
  cout<<"calificacion de artes:";
  cin>>art;
  
  
  prom=(mat+esp+cien+soc+art)/5;
  
  cout<<"promedio:"<<prom<<"/n";
  
  if (prom<7){
      cout<<"Reprobado";
      
  }else{
      cout<<"Aprobado";
  }
    
    
    
    
    
    
    

    return 0;
}
