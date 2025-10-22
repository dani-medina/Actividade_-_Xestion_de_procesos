# Actividade - Xestión de procesos

## Requirimentos

Ter unha máquina (real ou virtual) con GNU/Linux.

## Exercicio 1

Lanza o aplicativo Firefox. Investiga os seguintes parámetros:

- Cal é o seu pid.
- Cal é o pid do seu pai.
- Obtén a árbore xenealóxica do proceso Firefox.

## Exercicio 2

Xogando co proceso anterior:

- Obtén información detallada do estado do proceso.
- Envía ao proceso o sinal de terminación co comando kill. Senón respondese, como terías que rematar o proceso?

## Exercicio 3

Lanza de novo o Firefox. 

- Detén o novo proceso, non o termines, co mando kill. Comproba que non podes iteratuar co proceso. 
- Revisa o estado do proceso e comproba que está *Stoped*.
- Consúltao tamén coa orde ps.
- Fai que o proceso volva a executarse coa orde kill.

## Execicio 4

Lanza un terminal. Executa 

```bash
dd if=/dev/urandom of=/tmp/Arquivo1G.bin bs=1M count=10000
```

Se remata moi rápido engade un 0 ao parámero count e volve a executalo.

Analiza coas ordes vistas o efecto de facer Ctrl + Z e Ctrl + C. Como volves a executar un proceso sobre o que fixeches Ctrl + Z?

## Exercicio 5

Lanza un terminal. Executa 

```bash
dd if=/dev/urandom of=/tmp/Arquivo1G.bin bs=1M count=10000
```

Se remata moi rápido engade un 0 ao parámero count e volve a executalo.

Executa a orde *top* noutro terminal e analiza os resultados que obervas. Valora o consumo de recursos (cpu, memoria, carga do sistema...)



## Exercicio 6

Sobre unha máquina virtual, conéctate por ssh.
Na pantalla da máquina lanza o comando top.
Vía ssh lanza un proceso longo, como calquera dos anteriores.

Pecha a ventá coa sesión ssh. Que pasou co comando anterior? Segue visible no top?.

Repite o proceso executando o comando en segundo plano (&). Que pasou agora cando pechaces a ventá da sesión ssh?

Investiga que tes que utilizar para que un comando lanzado por ssh non finalice cando pechas a sesión ssh e poidas ver os resultados que este produciu.

## Exercicio 7

Investiga que pasa nestas situacións:
comando1 ; comando2 ; comando3.
comando1 && comando2
comando1 || comando2



## Exercicio 8

O comando trap en bash permite executar antes de finalizar se se recibe unha sinal.

Crea un script chamado demo_trap.bash

```bash
#!/bin/bash

# Función de limpieza
limpar() {
  echo "Limpieza: cerrando recursos antes de salir..."
  sleep 2
  echo "Limpieza completada."
  exit 0
}

# Registrar el manejador para SIGTERM
trap limpar SIGTERM

echo "Proceso iniciado con PID $$"
while true; do
  echo "Trabajando..."
  sleep 3
done

```



Analiza o script. Verás que crea unha función (limpar) que se executa cando recibe o sinal SIGTERM.

Despois se mete nun bucle infinito que pon a mensaxe traballando cada 3 segundos.



Executa:

```
bash demo_trap.bash
```

Verás:

```
Proceso iniciado con PID 12345
Trabajando...
```

Logo, en outra terminal:

```
kill 12345
```

**Salida:**

```
Limpieza: cerrando recursos antes de salir...
Limpieza completada.
```

Aquí ves en tempo real que o proceso **recibe SIGTERM**, executa a función `limpar()` e termina limpamente.

### Contraste con kill -9

Se executas o mesmo script `demo_trap.sh`, e executas:

```
kill -9 12345
```

Non verás **ningún mensaxe de limpeza**.
O proceso simplemente desaparece porque `SIGKILL` **non pode ser capturado nin manexado**.

## Autor

Daniel Medina Méndez

[www.linkedin.com/in/daniel-medina-méndez](www.linkedin.com/in/daniel-medina-méndez)

## Licenza do documento

[![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)