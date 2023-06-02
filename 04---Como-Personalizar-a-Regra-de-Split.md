# Como personalizar a regra de Split

Aqui você encontra instruções de como personalizar o nó de split encaminhado ao PagBank.

## Estrutura esperada pelo PagBank

Para o endpoint /orders deve ser criado o nó splits:

```json
    "splits": {
        "method": "FIXED",
        "receivers": [
          {
            "account": {
              "id": "ACCO_A54FD6CD-E43F-4783-A7F4-XXXXXXXXX"
            },
            "amount": {
              "value": 1844
            }
          },
          {
            "account": {
              "id": "ACCO_B1BB0AD0-A8DE-441C-8007-XXXXXXXXX"
            },
            "amount": {
              "value": 3600
            }
          }
        ]
    }
```

### Explicação

Method -> Prevê o valor fixo ou percentual.

Receivers -> é o nó de array com os vendedores da transação. Importante o somatório de todos os valores declarados tem que corresponder a 100% do valor que o cliente paga.

## Personalizando o recebedor

Você deve personalizar a classe PagBank\SplitMagento\Gateway\Request\Split\ReciversDataRequest, implementando em seu módulo um di.xml, como:

´´´xml
    <!-- Add Sub Seller to request -->
    <type name="PagBank\SplitMagento\Gateway\Request\Split\ReciversDataRequest">
        <plugin name="pagbank_webkul_add_sub_seller" type="[Vendor]\[Module_Name]\Plugin\Gateway\Request\Split\SubSellerReciversDataRequest" sortOrder="10" />
    </type>
´´´

Sugerimos alterar apenas o recebedor secundário da transação, usando o método around para esse processo.

´´´php
    /**
     * Build.
     *
     * @param ReciversDataRequest $subject
     * @param callable            $proceed
     * @param array               $buildSubject
     *
     * @SuppressWarnings(PHPMD.StaticAccess)
     * @SuppressWarnings(PHPMD.UnusedFormalParameter)
     */
    public function aroundGetSecondarys(ReciversDataRequest $subject, callable $proceed, array $buildSubject)
    {
        $isEnabled = $this->helper->isEnabled();

        if (!$isEnabled) {
            return $proceed($buildSubject);
        }

        $secondary = [];

        /** @var PaymentDataObject $paymentDO **/
        $paymentDO = SubjectReader::readPayment($buildSubject);

        /** @var InfoInterface $payment **/
        $payment = $paymentDO->getPayment();

        /** @var Order $order **/
        $order = $payment->getOrder();

        $sellersData = $this->helper->getReciversData($order);

        foreach ($sellersData as $sellerData) {
            $secondary[] = [
                BaseDataRequest::RECEIVER_ACCOUNT => [
                    BaseDataRequest::RECEIVER_ACCOUNT_ID => $sellerData['pag_bank_id'],
                ],
                BaseDataRequest::RECEIVER_AMOUNT => [
                    BaseDataRequest::RECEIVER_AMOUNT_VALUE => $sellerData['pag_bank_amount'],
                ],
            ];
        }
        
        return $secondary;
    }
´´´

Note que no exemplo os valores de Seller Data são recebidos de um Helper do módulo que você criou, você pode trocar essa abordagem pela que desejar.

Alterando apenas a função de recebedor secundário, o módulo irá calcular e popular o primário já realizando a regra de calculo do valor para atender a regra de que o split teve ter 100% dos valores declarados.