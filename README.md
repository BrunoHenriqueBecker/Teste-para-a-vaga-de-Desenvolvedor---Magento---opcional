# Custom_StorePickup (Magento 2)

**Versão testada:** Magento Open Source **2.4.6-p5**
Compatível com 2.4.x.

Método de entrega **Retirado na Loja** (sem cotação externa).
Exibe opção no checkout e adiciona uma coluna **Método de Entrega** (filtrável) no grid de pedidos no Admin.

## O que faz
- Método de envio `custom_storepickup` com título **Retirado na Loja**.
- Não consulta frete externo; retorna tarifa fixa (default: 0, grátis).
- Mostra no checkout para seleção do cliente.
- No Admin, adiciona coluna **Método de Entrega** no grid de pedidos, com filtro, baseada no campo `shipping_description`.
- Configurável em **Lojas > Configuração > Vendas > Métodos de Envio > Retirado na Loja**.

## Instalação
1. Copie a pasta do módulo para `app/code/Custom/StorePickup` na sua loja Magento.
   ```bash
   mkdir -p app/code/Custom
   cp -R Custom/StorePickup app/code/Custom/StorePickup
   ```
   > Alternativamente, via Composer local (opcional): adicione ao `composer.json` raiz e rode `composer require custom/module-store-pickup:*`.

2. Limpe cache e registre módulo:
   ```bash
   php bin/magento module:enable Custom_StorePickup
   php bin/magento setup:upgrade
   php bin/magento setup:di:compile
   php bin/magento cache:flush
   ```

3. Ative e configure:
   - **Admin > Lojas > Configuração > Vendas > Métodos de Envio > Retirado na Loja**
   - Ativo = Sim, Título/Nome = “Retirado na Loja”, Preço = 0.00 (se quiser gratuito).

4. Verifique no checkout a opção de entrega.
   No Admin, vá em **Vendas > Pedidos** e confira a coluna **Método de Entrega** (com filtro).

## Desinstalação (opcional)
```bash
php bin/magento module:disable Custom_StorePickup
rm -rf app/code/Custom/StorePickup
php bin/magento setup:di:compile
php bin/magento cache:flush
```

## Notas
- O grid usa o campo `shipping_description` (já presente em `sales_order_grid`), garantindo filtro imediato sem alterações de DB.
- Caso utilize versões muito antigas (<2.3), ajuste namespaces se necessário.
