# teste_nota_aluno

# Crie um programa que solicite ao aluno qual a nota da sua prova (0 a 20 valores).
# Com base nesta nota, deverá indicar se o aluno passou ou reprovou (assuma notas acima de 9.5 como validado).
# Apresente a classificação da nota do aluno, atendendo à seguinte tabela:
# abaixo de 9.5 valores - não satisfaz
# entre 9.5 (incluso) a 15 valores - satisfaz
# entre 15 (incluso) a 20 valores - satisfaz muito
# 20 valores exatos - excelente
# Recusar notas fora do intervalo de 0 a 20 valores.

nota = float(input("Indique a sua nota (0 a 20 valores): "))

if nota < 0 or nota < 9.5:
    print("Não satisfaz, reprovou.")
elif nota == 9.5 or nota < 15:
    print("Satisfaz, aprovado.")
elif nota == 15 or nota < 20:
    print("Satisfaz muito, aprovado.")
elif nota == 20:
   print("Excelente, aprovado.")
else:
    print("Valor incorreto.")
