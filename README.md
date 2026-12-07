# Quiz
# Quiz in Python 

pontuacao = 0

encerrar = False

perguntas = [
    
    "1) Qual planeta é conhecido como o Planeta Vermelho?",
    
    "2) Qual é a capital do Brasil?",
    
    "3) Quantos lados tem um hexágono?",
    
    "4) Em que continente fica o Egito?"
]

respostas_certas = [
    
    "marte",
    "brasilia",
    "6",
    "africa"
]

indice = 0

for pergunta in perguntas:
    if encerrar:
        break

    tentativas = 0
    max_tentativas = 2

    while tentativas < max_tentativas and not encerrar:
        print(pergunta)
        resposta = input("Sua resposta (ou 'sair' para encerrar): ")

        if resposta == "sair" or resposta == "SAIR":
            encerrar = True
            break

        if resposta == "":
            print("Você não digitou nada. Tente novamente.")
            tentativas = tentativas + 1
            continue

        if resposta == respostas_certas[indice]:
            print("Acertou! +10 pontos.")
            pontuacao = pontuacao + 10
            break
        else:
            tentativas = tentativas + 1
            if tentativas < max_tentativas and not (resposta == ""):
                print("Resposta incorreta. Mais uma tentativa!")
            else:
                print("Não foi dessa vez.")

    indice = indice + 1

print("\n--- RESULTADO FINAL ---")

print("Pontuação:", pontuacao)

if pontuacao >= 30 and not encerrar:

    print("Mandou muito bem no quiz geral!")
elif pontuacao >= 10:

    print("Boa pontuação!")
else:

    print("Dá para melhorar na próxima!")



