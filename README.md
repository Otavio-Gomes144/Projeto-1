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

Projeto - 4

    tentar = "S"
    while tentar == "S":
        # temperature convertion program
        # .replace(",","."))---> Troca virgulas por pontos
        temp = float(input("Qual a temperatura local?: ").replace(",", "."))
        # .strip()---> Tira os espaços do começo e do fim
        unit = input("Qual é a medida (F/C)?:").strip().upper()
        if unit == "C":  # .upper()---> pega a letra em minusculo e transforma em maiusculo
            temp = (9 * temp) / 5 + 32
            print(f"A temperatura é de {temp:.1f} °F")
        elif unit == "F":
            temp = (temp - 32) / 1.8
            print(f"A temperatura é de {temp:.1f} °C")
        else:
            print(f"{unit} não é válido")
        tentar = input("Quer tentar dnv? (S/N)").strip().upper()[:1] #Fatiamento pega apenas a primeira letra da resposta
    print("Ok, até a próxima!")
    
    #"SIM"[:1]   # "S"
    #"NAO"[:1]   # "N"
    #"S"[:1]     # "S"
    #""[:1]      # ""  (se a pessoa só apertar Enter, não dá erro)
    
    #palavra = "PYTHON"
    #palavra[:1]    # "P"
    #palavra[:3]    # "PYT"
    #palavra[2:4]   # "TH"
    #palavra[2:]    # "THON"
