Welcome to the Game wiki!
#include<iostream>
#include<cstdlib>           //для генерирования
#include<ctime>             //случайных чисел
using namespace std;

bool number_kart[36];   //массив для хранения уникального номера карты

int& proverka_vipadenia_chisla(int &GENERIIK_SHISLO);       //проверка уникальности числа(если число уже было, возвращает другое число)

void view_kart(int kart);                                   //отображает номинал и масть карты

int main()
{
    setlocale(LC_ALL,"Rus");            //русский язык
    
    int kol_vo_igrokov=0;
    
    cout<<"Введите кол-во игроков(от 1 до 8): ";
    
    cin>>kol_vo_igrokov;
    
    //выделяем память под двумерный массив [кол-во игроков][кол-во карт]
    
    int **kart_igrokov=new int*[kol_vo_igrokov];        //выделяем память под кол-во игроков
    
    register int i=0,j=6;
    
    for(i=0;i<kol_vo_igrokov;i++)                       //и под 6 карт
    {
        kart_igrokov[i]=new int[j];
        
        for(j=0; j<6;j++)
            kart_igrokov[i][j]=0;
    }
    
    
    //обнуляем массив bool number_kart[36]
    for(i=0;i<36;i++)
        number_kart[i]=false;
    
    
    srand(time(0));
    
    int generik_chislo=0;                   //сгенерированное число
    
    int number_igrok=0;                     //номер игрока, которому раздается карта
    
    int counter=0;                          //сдаем карты три раза(сначала по одной, потом по две, потом по три)
    
    j=0;
    
    //раздаем по одной карте
    counter=1;
    
    while(counter>0)
    {
        number_igrok=0;
        
        while(number_igrok<kol_vo_igrokov)
        {
            generik_chislo=rand()%36;                                   //генерируем число от 0 до 35
            generik_chislo=proverka_vipadenia_chisla(generik_chislo);   //проверяем уникальность числа
            
            kart_igrokov[number_igrok][j]=generik_chislo;
            
            number_igrok++;
        }
        counter--;
        j++;
    }
   
    
    
    //раздаем по две карты
    counter=2;
    
    while(counter>0)
    {
        number_igrok=0;
        
        while(number_igrok<kol_vo_igrokov)
        {
            generik_chislo=rand()%36;                                   //генерируем число от 0 до 35
            generik_chislo=proverka_vipadenia_chisla(generik_chislo);   //проверяем уникальность числа
            
            kart_igrokov[number_igrok][j]=generik_chislo;
            
            number_igrok++;
        }
        counter--;
        j++;
    }

    
    
    //раздаем по три карты
    counter=3;
    
    while(counter>0)
    {
        number_igrok=0;
        
        while(number_igrok<kol_vo_igrokov)
        {
            generik_chislo=rand()%36;                                   //генерируем число от 0 до 35
            generik_chislo=proverka_vipadenia_chisla(generik_chislo);   //проверяем уникальность числа
            
            kart_igrokov[number_igrok][j]=generik_chislo;
            
            number_igrok++;
        }
        counter--;
        j++;
    }
    
    
    //выводим выпавшие у игроков карты
    
    for(i=0;i<kol_vo_igrokov;i++)
    {
        cout<<"У игрока "<<i+1<<" след. карты:  ";
        
        for(j=0; j<6;j++)
        {
            int temp=kart_igrokov[i][j];
            view_kart(temp);
        }
        
        cout<<endl;
    }
  
    
    
    //освобождаем память
    for(i=0;i<kol_vo_igrokov;i++)
        delete [] kart_igrokov[i];
    
    delete [] kart_igrokov;
    
    
    return 0;
}



int& proverka_vipadenia_chisla(int &GENERIIK_SHISLO)
{
    if(number_kart[GENERIIK_SHISLO]==false)         //если число не выпадало
    {
        number_kart[GENERIIK_SHISLO]=true;          //ставим, что оно выпало
        return GENERIIK_SHISLO;                     //и возвращаем его
    }
    else                                            //иначе, если выпадало
    {
        for(int i=0;i<36;i++)                       //ищем число, которое не выпало
        {
            if(number_kart[i]==false)               //если числа не было
            {
                GENERIIK_SHISLO=i;                  //присваиваем ему значение
                number_kart[i]=true;                //отмечаем, что значение присвоено
                
                return GENERIIK_SHISLO;             //возвращаем его
            }
        }
    }
    
    cout<<"Ошибка"<<endl;
    exit(0);
}



void view_kart(int kart)
{
    char rank[36][3]={"A","6","7","8","9","10","J","Q","K",     //номинал карты
        "A","6","7","8","9","10","J","Q","K",
        "A","6","7","8","9","10","J","Q","K",
        "A","6","7","8","9","10","J","Q","K"};
    
    int suit[36]={3,3,3,3,3,3,3,3,       //черви
        4,4,4,4,4,4,4,4,       //буби
        5,5,5,5,5,5,5,5,       //трефы
        6,6,6,6,6,6,6,6};
    cout<<rank[kart]<<(char)suit[kart]<<" ";                                    //вывод
}