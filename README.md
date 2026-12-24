# Projeto-1

    import random
    jogar = "s"
    while jogar == "s":
        secreto = random.randint(1, 100)
        palpite = int(input("Qual o seu palpite:"))
        tentativas = 1 
    while palpite != secreto and tentativas < 7:
        if secreto > palpite:
            print("É maior")
        else:
            print("É menor")

        restantes = 7 - tentativas
        print(f"Faltam {restantes} tentativas restantes")
        palpite = int(input("Qual o seu palpite: "))
        tentativas += 1

    if palpite == secreto:
        print(f"Vc acertou, o número certo é {secreto}")
        print(f"Você precisou de {tentativas} tentativas!")
    else:
        print(f"Você perdeu! O número era {secreto}")
    jogar = input("Quer jogar dnv? (s/n)").lower()

#Projeto-2

    operator = input("Enter in operator (+ -  * /): ")
    num1 = float(input("Enter the first number: "))
    num2 = float(input("Enter the second number: "))
    
    if operator == "+":
        result = num1 + num2
        print(round(result, 3))
    elif operator == "-":
        result = num1 - num2
        print(round(result, 3))
    elif operator == "*":
        result = num1 * num2
        print(round(result, 3))
    elif operator == "/":
        result = num1 / num2
        print(round(result, 3))
    else:
        print(f"'{operator}' is an invalid operator")

Projeto-3

    nickname = input("Qual o seu nickname? ")
    idade = int(input("Qual a sua idade? "))
    nivel = int(input("Qual o seu nível? "))
    xp = int(input("Quanto de XP você tem? "))
    moedas = float(input("Quantas moedas você tem? "))
    novo_nivel = nivel + 5
    
    print(f"Olá {nickname}, você tem {idade} anos, está no nível {nivel} com {xp} de XP e possui {moedas} moedas.")
    print(f"Mais 5 níveis foram adicionados, agora você está no nível {novo_nivel}.")

Projeto-4

        weight = float(input("Digite o seu peso: "))
    unit = input("Digite a unidade de medida do seu peso (K ou L): ").upper()
    
    if unit == "K":
        print(f"Seu peso é {round(weight * 2.205, 2)} Lbs.")
    elif unit == "L":
        print(f"Seu peso é {round(weight / 2.205, 2)} Kg.")
    else:
        print(f"'{unit}' é uma unidade de medida inválida.")
