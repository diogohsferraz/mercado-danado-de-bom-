# Homologação PagBank (Moderninha Smart 2)

O portal pede três coisas: o APK, o vídeo de demonstração e um usuário e senha para teste.

## 1. APK (release assinado)

O GitHub Actions gera o APK assinado quando os dois segredos abaixo estão cadastrados no repositório (**Settings → Secrets and variables → Actions → New repository secret**):

| Nome do segredo | Conteúdo |
|---|---|
| `ASSINATURA_ARQUIVO_BASE64` | o texto do arquivo `ASSINATURA_ARQUIVO_BASE64.txt` |
| `ASSINATURA_SENHA` | a senha do arquivo `ASSINATURA_SENHA.txt` |

Depois, em **Actions → App Android (maquininha PagBank) → Run workflow**, baixe o artefato `totem-danado-de-bom-apk` e envie à PagBank o arquivo **`release/app-release.apk`**. O passo "Conferir assinatura do release" mostra o certificado usado.

Guarde o `danado.jks` e a senha fora do GitHub (por exemplo, num cofre de senhas). Toda atualização do app precisa da mesma chave. Se ela se perder, o app tem de ser homologado de novo com outro nome de pacote.

## 2. Usuário e senha para teste (texto para colar no portal)

```
O app não tem login: ele abre o totem de autoatendimento do mercado.

PRIMEIRA ABERTURA (configuração do app)
- Endereço do sistema: já vem preenchido
- Código da loja: loja1
- PIN de configuração: crie 1234 (4 a 8 números)

PAINEL ADMINISTRATIVO (para estorno e conferência das vendas)
- Toque no ⚙ no canto superior direito do totem
- PIN: 1234

CLIENTES DE TESTE (para pagar com saldo ou abrir a cervejeira)
- Adulto verificado: CPF 111.222.333-96 / PIN 1234
- Menor de idade (deve ser bloqueado): CPF 964.197.523-45 / PIN 1234
- Verificação pendente (deve ser bloqueado): CPF 133.456.789-18 / PIN 1234

CUPOM DE TESTE: BEMVINDO10 (10% em compras acima de R$ 20)

Pagamentos com cartão e Pix são feitos pela PlugPag na própria máquina.
Os dados são de demonstração e ficam só no aparelho. Não há emissão de NFC-e no ambiente de teste.
```

## 3. Roteiro do vídeo de demonstração (3 a 5 minutos)

Grave a tela da maquininha DEBUG com o celular, em pé, com boa luz. Fale o que está fazendo ou coloque legendas.

1. **Abertura e configuração:** abra o app "Danado de Bom". Na primeira tela, mostre o endereço, digite `loja1`, crie o PIN `1234`, marque "Fixar o app na tela" e salve. O totem abre.
2. **Montar o carrinho:** leia um produto com o leitor de código de barras USB (ligado pelo hub USB-C) ou pelo botão "Escanear código de barras" (câmera). Depois adicione outro pelo catálogo e mostre o carrinho com o total.
3. **Crédito aprovado:** toque em "Pagar" e escolha crédito. Mostre as mensagens da PlugPag ("aproxime ou insira o cartão", senha), a aprovação e o **comprovante impresso**. Mostre o botão de reimprimir a via do cliente.
4. **Débito:** repita com débito.
5. **Pix:** pague com Pix. Mostre o QR Code na tela da máquina e a confirmação.
6. **Recusa e cancelamento:** comece um pagamento e cancele no meio. Mostre que o totem volta ao carrinho sem registrar a venda.
7. **Estorno:** toque no ⚙, digite o PIN 1234, abra "Vendas e relatórios", toque na venda do crédito, use "Estornar venda" e mostre o estorno aprovado na máquina.
8. **Venda 18+ e cervejeira:** toque em "Abrir cervejeira". Identifique-se com o CPF do adulto (abre) e depois com o do menor (bloqueado).
9. **Modo quiosque:** mostre que o botão voltar não sai do totem e que a configuração pede o PIN.

## 4. Antes de enviar

- Faça todos os testes acima na maquininha DEBUG com o `app-debug.apk`.
- Confira se o código de ativação da PlugPag foi aplicado (Painel → Lojas e totens → Maquininha PagBank Smart).
- Nas máquinas de produção, troque o PIN do painel (Configurações) e o PIN de configuração do app: o PIN 1234 é só para teste.
