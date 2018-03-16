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


## Dificuldades e Melhorias

### Coisas a melhorar

As classes das primitivas podem ser melhor otimizadas.

### T1:
Um problema com as classes inicialmente fazia com que todos os pixel fossem pintados com a cor branca

![](https://i.imgur.com/oWPbC3r.png)


#Referências e Bibliografia