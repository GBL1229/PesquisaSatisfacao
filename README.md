# Inicialização dos contadores
excelente = 0
ruim = 0

# Teste com 50 entrevistado
for i in range(1, 50):
    print(f"\n--- Entrevistado {i} ---")
    nome = input("Digite o nome: ")
    idade = input("Digite a idade: ")
    
    print("1: EXCELENTE | 2: RUIM")
    opiniao = input("Sua opinião: ")

    if opiniao == '1':
        excelente += 1
    elif opiniao == '2':
        ruim += 1

print("\n" + "="*40)
print("RESULTADOS FINAIS DA PESQUISA")
print(f"a) Quantidade de respostas 'EXCELENTE': {excelente}")
print(f"c) Quantidade de respostas 'RUIM': {ruim}")
print("="*40)
