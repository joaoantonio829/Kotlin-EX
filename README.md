# 📘 Lista de Exercícios – Estrutura Sequencial (Kotlin)

Neste repositório estão as resoluções dos exercícios de Estrutura Sequencial.
Cada exercício possui sua solução em Kotlin conforme o modelo abaixo.

---

## ✅ Exercício 01

```kotlin
fun main() {
 
    var entrada_celsius = 30
    var F = entrada_celsius * 9/5 + 32
    
    print(F)
    
}

```

---

## ✅ Exercício 02

```kotlin
fun main() {
    
    var entrada_fahrenheit = 77
    
    // C = (F - 32) * 5/9
    var C = (entrada_fahrenheit - 32) * 5/9
    
    print(C)
    
}

```

---

## ✅ Exercício 03

```kotlin
fun main() {
    
    val PI = 3.14
    var raio = 5.0
    var altura = 10.0
    
    var volume = PI * raio * raio * altura
    
    print(volume)
    
}

```

---

## ✅ Exercício 04

```kotlin
fun main() {

    var distancia = 240.0
    var consumo = 12.0

    var litros = distancia / consumo

    print("A quantidade de combustível gasta na viagem é de ")
    print(litros)
    print(" litros")

}


```

---

## ✅ Exercício 05

```kotlin
fun main() {
    
    var valor_original = 500.0
    var meses_atraso = 2
    var taxa_juros = 5.0
    
    // valor = valor_original * (1 + (taxa_juros / 100) * meses_atraso)
    var valor_final = valor_original * (1 + (taxa_juros / 100) * meses_atraso)
    
    print(valor_final)
    
}

```

---

## ✅ Exercício 06

```kotlin
fun main() {

    var A = 5
    var B = 10

    var temp = A
    A = B
    B = temp

    print(A)
    print(" ")
    print(B)

}

```

---

## ✅ Exercício 07

```kotlin
fun main() {

    var n1 = 1
    var n2 = 2
    var n3 = 3
    var n4 = 4

    // Adições
    print(n1 + n2)
    print(" ")
    print(n1 + n3)
    print(" ")
    print(n1 + n4)
    print(" ")
    print(n2 + n3)
    print(" ")
    print(n2 + n4)
    print(" ")
    print(n3 + n4)

    print("\n")

    // Multiplicações
    print(n1 * n2)
    print(" ")
    print(n1 * n3)
    print(" ")
    print(n1 * n4)
    print(" ")
    print(n2 * n3)
    print(" ")
    print(n2 * n4)
    print(" ")
    print(n3 * n4)

}
```

---

## ✅ Exercício 08

```kotlin
fun main() {

    var comprimento = 5
    var largura = 3
    var altura = 2

    var volume = comprimento * largura * altura

    print(volume)

}

```

---

## ✅ Exercício 09

```kotlin
fun main() {

    var numero = 5

    var quadrado = numero * numero

    print(quadrado)

}

```

---

## ✅ Exercício 10

```kotlin
fun main() {

    var num1 = 10
    var num2 = 5

    var diferenca = num1 - num2

    print(diferenca)

}

```

---

## ✅ Exercício 11

```kotlin
fun main() {

    var dolar = 50.0
    var cotacao = 5.26

    var real = dolar * cotacao

    print(real)

}

```

---

## ✅ Exercício 12

```kotlin
fun main() {

    var real = 100.0
    var cotacao = 5.60

    var dolar = real / cotacao

    print(dolar)

}

```

---

## ✅ Exercício 13

```kotlin
fun main() {

    var n1 = 2
    var n2 = 3
    var n3 = 4

    var soma = (n1 * n1) + (n2 * n2) + (n3 * n3)

    print(soma)

}
```

---

## ✅ Exercício 14

```kotlin
fun main() {

    var n1 = 2
    var n2 = 3
    var n3 = 4

    var soma = n1 + n2 + n3

    var quadrado = soma * soma

    print(quadrado)

}

```

---

## ✅ Exercício 15

```kotlin
fun main() {

    var n1 = 2
    var n2 = 3
    var n3 = 4
    var n4 = 5

    var produto = n1 * n3
    var soma = n2 + n4

    print(produto)
    print(" ")
    print(soma)

}

```

---

## ✅ Exercício 16

```kotlin
fun main() {

    var salario = 1000.0
    var porcentagem = 10.0

    var aumento = salario * (porcentagem / 100)
    var novoSalario = salario + aumento

    print(novoSalario)
    print(" ")
    print(aumento)

}

```

---

## ✅ Exercício 17

```kotlin
fun main() {
	
    val PI = 3.14
    var raio = 5.0

    var area = PI * raio * raio

    print(area)

}
```

---

## ✅ Exercício 18

```kotlin
fun main() {

    var candidato1 = 200.0
    var candidato2 = 150.0
    var candidato3 = 100.0
    var nulos = 50.0
    var brancos = 30.0

    var total = candidato1 + candidato2 + candidato3 + nulos + brancos

    var p1 = (candidato1 / total) * 100
    var p2 = (candidato2 / total) * 100
    var p3 = (candidato3 / total) * 100
    var pnulos = (nulos / total) * 100
    var pbrancos = (brancos / total) * 100

    print(total)
    print("\n")

    print(p1)
    print("\n")
    print(p2)
    print("\n")
    print(p3)
    print("\n")
    print(pnulos)
    print("\n")
    print(pbrancos)

}

```

---

## ✅ Exercício 19

```kotlin
fun main() {

    var v1 = 10
    var v2 = 5

    var soma = v1 + v2
    var subtracao = v1 - v2
    var multiplicacao = v1 * v2
    var divisao = v1 / v2

    print(soma)
    print("\n")
    print(subtracao)
    print("\n")
    print(multiplicacao)
    print("\n")
    print(divisao)

}

```

---

## ✅ Exercício 20

```kotlin
fun main() {

    var base = 2
    var expoente = 3

    var resultado = base * base * base

    print(resultado)

}

```

---

## ✅ Exercício 21

```kotlin
fun main() {
	val PI = 3.141
    var raio = 5.0

    var volume = (4.0 / 3.0) * PI * raio * raio * raio

    print(volume)

}

```

---

## ✅ Exercício 22

```kotlin
fun main() {

    var base = 2
    var expoente = 3

    var resultado = Math.pow(base.toDouble(), expoente.toDouble())

    print(resultado)

}
```
---

## ✅ Exercício 23

```kotlin
fun main() {

    var pes = 10.0

    var metros = pes * 0.3048

    print(metros)

}

```

---

## ✅ Exercício 24

```kotlin
import kotlin.math.pow

fun main() {

    var base = 16.0
    var indice = 2.0

    var resultado = base.pow(1.0 / indice)

    print(resultado)

}
```

---

## ✅ Exercício 25

```kotlin
fun main() {

    var numero = 5

    var sucessor = numero + 1
    var antecessor = numero - 1

    print(sucessor)
    print(" ")
    print(antecessor)

}
```

---

## ✅ Exercício 26

```kotlin
fun main() {

    var n1 = 10
    var n2 = 2

    var divisao = n1 / n2

    var quadrado = divisao * divisao

    print(quadrado)

}


```

---

## ✅ Exercício 27

```kotlin
fun main() {

    var n1 = 10
    var n2 = 5

    var maior: Int
    var menor: Int

    if (n1 > n2) {
        maior = n1
        menor = n2
    } else {
        maior = n2
        menor = n1
    }

    var diferenca = maior - menor

    print(diferenca)

}

```

---

## ✅ Exercício 28

```kotlin
fun main() {

    var numero = -5

    if (numero > 0) {
        print("Positivo")
    } else if (numero < 0) {
        print("Negativo")
    } else {
        print("Zero")
    }

}

```

---

## ✅ Exercício 29

```kotlin
fun main() {

    var n1 = 7.0
    var n2 = 6.0
    var n3 = 4.0
    var n4 = 5.0

    var media = (n1 + n2 + n3 + n4) / 4

    print(media)
    print(" ")

    if (media >= 5) {
        print("Aprovado")
    } else {
        print("Reprovado")
    }

}

```

---

## ✅ Exercício 30

```kotlin
fun main() {

    var n1 = 6.0
    var n2 = 7.0
    var n3 = 5.0
    var n4 = 8.0

    var media = (n1 + n2 + n3 + n4) / 4

    print(media)
    print(" ")

    if (media > 7) {
        print("Aprovado")
    } else {

        var exame = 6.0

        var novaMedia = (media + exame) / 2

        print(novaMedia)
        print(" ")

        if (novaMedia > 5) {
            print("Aprovado em exame")
        } else {
            print("Reprovado")
        }
    }

}

```


