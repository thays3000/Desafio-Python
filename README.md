# Desafio-Python
Primeiro desafio Python
# agenda.py

contatos = []

def menu():
    print("\n=== AGENDA DE CONTATOS ===")
    print("1 - Adicionar contato")
    print("2 - Listar contatos")
    print("3 - Editar contato")
    print("4 - Marcar/Desmarcar favorito")
    print("5 - Listar favoritos")
    print("6 - Deletar contato")
    print("0 - Sair")

def adicionar_contato():
    nome = input("Nome: ")
    telefone = input("Telefone: ")
    email = input("Email: ")
    contato = {
        "nome": nome,
        "telefone": telefone,
        "email": email,
        "favorito": False
    }
    contatos.append(contato)
    print("✅ Contato adicionado com sucesso!")

def listar_contatos():
    if not contatos:
        print("Nenhum contato cadastrado.")
        return
    print("\n--- LISTA DE CONTATOS ---")
    for i, c in enumerate(contatos):
        fav = "⭐" if c["favorito"] else ""
        print(f"{i} - {c['nome']} | {c['telefone']} | {c['email']} {fav}")

def editar_contato():
    listar_contatos()
    if not contatos:
        return
    try:
        i = int(input("Digite o número do contato que deseja editar: "))
        if 0 <= i < len(contatos):
            nome = input("Novo nome (ou enter p/ manter): ")
            telefone = input("Novo telefone (ou enter p/ manter): ")
            email = input("Novo email (ou enter p/ manter): ")

            if nome: contatos[i]["nome"] = nome
            if telefone: contatos[i]["telefone"] = telefone
            if email: contatos[i]["email"] = email

            print("✏️ Contato atualizado!")
        else:
            print("Contato inválido.")
    except ValueError:
        print("Entrada inválida.")

def favoritar_contato():
    listar_contatos()
    if not contatos:
        return
    try:
        i = int(input("Digite o número do contato: "))
        if 0 <= i < len(contatos):
            contatos[i]["favorito"] = not contatos[i]["favorito"]
            status = "⭐ Favorito" if contatos[i]["favorito"] else "❌ Removido dos favoritos"
            print(status)
        else:
            print("Contato inválido.")
    except ValueError:
        print("Entrada inválida.")

def listar_favoritos():
    favoritos = [c for c in contatos if c["favorito"]]
    if not favoritos:
        print("Nenhum contato favorito.")
        return
    print("\n--- CONTATOS FAVORITOS ---")
    for c in favoritos:
        print(f"{c['nome']} | {c['telefone']} | {c['email']} ⭐")

def deletar_contato():
    listar_contatos()
    if not contatos:
        return
    try:
        i = int(input("Digite o número do contato a deletar: "))
        if 0 <= i < len(contatos):
            deletado = contatos.pop(i)
            print(f"🗑️ Contato {deletado['nome']} deletado com sucesso!")
        else:
            print("Contato inválido.")
    except ValueError:
        print("Entrada inválida.")

def main():
    while True:
        menu()
        opcao = input("Escolha uma opção: ")
        if opcao == "1":
            adicionar_contato()
        elif opcao == "2":
            listar_contatos()
        elif opcao == "3":
            editar_contato()
        elif opcao == "4":
            favoritar_contato()
        elif opcao == "5":
            listar_favoritos()
        elif opcao == "6":
            deletar_contato()
        elif opcao == "0":
            print("👋 Saindo da agenda...")
            break
        else:
            print("Opção inválida.")

if __name__ == "__main__":
    main()
