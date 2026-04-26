# Inicialização dos contadores
excelente = 0
ruim = 0

# Teste com 10 entrevistado
for i in range(1, 11):
    print(f"\n--- Entrevistado {i} ---")
    nome = input("Digite o nome: ")
    idade = input("Digite a idade: ")
    
    print("1: EXCELENTE | 2: BOM | 3: RUIM")
    opiniao = input("Sua opinião: ")

    if opiniao == '1':
        excelente += 1
        if opiniao == '2':
        excelente += 1
    elif opiniao == '3':
        ruim += 1

print("\n" + "="*40)
print("RESULTADOS FINAIS DA PESQUISA")
print(f"a) Quantidade de respostas 'EXCELENTE': {excelente}")
print(f"b) Quantidade de respostas 'BOM': {bom}")
print(f"c) Quantidade de respostas 'RUIM': {ruim}")
print("="*40)
