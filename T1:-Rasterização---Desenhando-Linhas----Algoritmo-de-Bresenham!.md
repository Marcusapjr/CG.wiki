# Definição

O objetivo deste trabalho é a familiarização com algortimos de rasterização utilizados em computação gráfica.

Neste trabalho devemos implementar algoritmos para a rasterização de pontos e linhas. Triângulos deverão ser desenhados através da rasterização das linhas que compõe suas arestas.

Para esta atividade nos foi fornecido um _framework_ desenvolvido pelo professor, que simula o acesso a memória de vídeo.

# Primeira Parte - Desenhando pixels

Primeiro criamos classes para cor, e as primitivas: ponto, linha e triângulo para uma melhor modularização do código.

Desenvolvemos a função PutPixel que tem como objetivo rasterizar um ponto na tela:
    
    void PutPixel(Point p) {
     FBptr[4*p.x + 4*p.y*IMAGE_WIDTH + 0] = p.color.R;
	 FBptr[4*p.x + 4*p.y*IMAGE_WIDTH + 1] = p.color.G;
	 FBptr[4*p.x + 4*p.y*IMAGE_WIDTH + 2] = p.color.B;
	 FBptr[4*p.x + 4*p.y*IMAGE_WIDTH + 3] = p.color.A;
    };

## Primeiro teste

Pintamos dois pixels na tela:

    Point p1(5, 2, red); 
    Point p2(6, 4, blue);
    
    PutPixel(p1);
    PutPixel(p2);

![](https://i.imgur.com/TFGO70j.png)

## Segundo teste

Desenhando pixels aleatórios na tela:

    Point p(rand()%512,rand()%512, Color( rand()%255, rand()%255, rand()%255, 255));
    PutPixel(p);

Como a tela é atualizada continuamente, e a posição do pixel muda aleatoriamente, o programa continua pintando pixels.

![](https://i.imgur.com/ERDtfqU.png)


# Segunda Parte: Desenhando Linhas

Para desenharmos linhas usaremos o algoritmo de Bresenham, apresentando em aula com algumas modificações.
Partindo do algoritmo do Ponto Médio, presente no livro do Foley:

    void DrawLine(Point v0, Point v1){
	int dx = v1.x - v0.x;
	int dy = v1.y - v0.y;	
	int d = 2* dy - dx; //valor inicial do erro
	int incE = 2* dy;  	 	
	int incNE = 2* (dy-dx);
	int x = v0.x;
	int y = v0.y;

	PutPixel(Point(x,y, Color(v0.color)));

	while(x < v1.x){
		if (d <= 0){
			d += incE;
			x++;
		}
		else {
			d += incNE;
			x++;
			y++;
		}
		PutPixel(Point(x,y, Color(v0.color))); //Desenha o proximo pixel

	}

Porém o algoritmo funciona apenas para linhas presente no primeiro octante! O ponto vermelho desenhado, tem ponto inicial na origem (0,0) e ponto final no meio da tela (256,256). Note o ponto azul que deveria ser uma reta com os pontos (256,150) (511,0). 

![](https://i.imgur.com/DaKrG6g.png)

Portanto uma generelização deve ser aplicada por meio de simetrias.

    void DrawLine(Point v0, Point v1){
	
	int dx = v1.x - v0.x;
	int dy = v1.y - v0.y;
	int diry = 1;
	bool troca = false;

	if ((dy) > abs(dx)){
		troca = true;
		std::swap(v0.x, v0.y);
		std::swap(v1.x, v1.y);
		dx = v1.x - v0.x;
		dy = v1.y - v0.y;
	}

	if (dx<=0){
		DrawLine(v1, v0);
		return;
	}

	if(dy<0){
		dy = -dy;
		diry = -1;
	}
	
	int d = 2* dy - dx; //valor inicial do erro
	int incE = 2* dy;  	 	
	int incNE = 2* (dy-dx);
	int x = v0.x;
	int y = v0.y;

	if(troca){
		PutPixel(Point(y,x, Color(v1.color)));
	}
	else{
		PutPixel(Point(x,y, Color(v0.color))); //Desenha o pixel inicial		
	}

	while(x < v1.x){
		if (d <= 0){
			d += incE;
			x++;
		}
		else {
			d += incNE;
			x++;
			y = y + diry;
		}
		if(troca){
			PutPixel(Point(y,x, Color(v1.color)));
		}
		else{
			PutPixel(Point(x,y, Color(v0.color))); //Desenha o proximo pixel
		}
	}
    }




Resultado obtido:

![](https://i.imgur.com/CX3KBDx.png)

#Terceira Parte: Desenhando triangulos

A função DrawTriangle, nada mais é do a chamada da função DrawLine 3 vezes, desenhando as arestas entre os vértices fornecidos.

    Point pt1(100, 100, green);
	Point pt2(150, 200, blue);
	Point pt3(400, 350, red);
    DrawTriangle(pt1, pt2, pt3);

![](https://i.imgur.com/p5rYvmo.png)


## Dificuldades e Melhorias

A generalização do algoritmo de Bresenham foi sem dúvidas a maior dificuldade alcançada, a função desenvolvida ainda é deficiente no sentido de que não desenha linhas em todos os octantes, como podemos ver abaixo.

![](https://i.imgur.com/SuDviQT.png)

Aqui os pontos finais foram criados aleatoriamente, e o ponto inicial é o ponto (256,256).

A interpolação linear para a suavização das cores dos vértices não foi implementada. O uso desta fazia com que menos octantes "funcionassem" de forma desejada, o que reforça a necessidade de ajustes na implementação do algoritmo de desenhar as linhas.

As classes das primitivas podem ser melhor otimizadas, bem como fazer uso de bibliotecas como a glm.


#Referências e Bibliografia
 "Rasterization". Notas de aula do professor Christian Pagot. UFPB.
 https://github.com/ssloy/tinyrenderer/wiki/Lesson-1:-Bresenham%E2%80%99s-Line-Drawing-Algorithm
 https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm
 https://en.wikipedia.org/wiki/Linear_interpolation
 Computer graphics: principles and practice (2nd ed.). Foley, Dam, Feiner, Hughes.


