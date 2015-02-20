##FAQ

1. What is the trxType for a cancel Item ?
2. What are paymentTypeOpKey values in regards of TLog payment type or tenderType ?
3. Do lines of an item have to be aggregated or not ?

***

### TrxHeader

### TrxHeader

<table>
<tr>
<th>Transaction </th><th>TLog </th><th>Comments</th>
</tr>
<tr> <td>dateKey</td>
     <td>Header.datetime</td>
     <td></td>
</tr>
<tr> 
    <td>storeKey</td>
    <td>Header.stoAnabelKey</td>
    <td></td>
</tr>
<tr> 
    <td>trxKey</td>
    <td>?</td>
    <td></td> 
</tr>
<tr> 
    <td>recSrc</td>
    <td>?</td>
    <td></td> 
</tr>
<tr> 
    <td>trxType</td>
    <td>N|R|C</td>
    <td> Header.transactionType = "00":<br>S if Header.amountWithTaxes &gt; 0<br> R if Header.amountWithTaxes &lt; 0 <br>Header.transactionType = "02":C</td>
</tr>
<tr> 
    <td>cardKey</td>
    <td>ElectronicBanking.accountNumber if ElectronicBanking.tenderType in (51,52,53) </td>
    <td></td> 
</tr>
<tr> 
    <td>cardFlag</td>
    <td>1 if cardKey not empty</td>
    <td></td> 
</tr>
<tr> 
    <td>posId</td>
    <td>Header.positionId</td>
    <td></td> 
</tr>
<tr> 
    <td>posType</td>
    <td>selfscan if Header.selfScan = true</td>
    <td></td> 
</tr>
<tr> 
    <td>posTrxId</td>
    <td>Header.posTransactionId</td>
    <td></td> 
</tr>
<tr> 
    <td>trxBegDatetime</td>
    <td>Header.timestamp</td>
    <td></td> 
</tr>
<tr> 
    <td>trxEndDatetime</td>
    <td>Header.timestamp + Header.transactionDuration</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalAmtWtax</td>
    <td>Header.amountWithTaxes</td>
    <td></td> </tr>
<tr> 
    <td>trxItemNbr</td>
    <td># Item</td>
    <td>barcode != 999999999999 and barcode not a coupon</td> 
</tr>
<tr> 
    <td>custKey</td>
    <td>Header.fidIdent</td>
    <td></td> 
</tr>
<tr> 
    <td>accountKey</td>
    <td>?</td>
    <td></td> 
</tr>
<tr> 
    <td>storeDesc</td>
    <td>MANDALA</td>
    <td></td> 
</tr>
<tr> 
    <td>address1</td>
    <td>MANDALA</td>
    <td></td> 
</tr>
<tr> 
    <td>address2</td>
    <td>MANDALA</td>
    <td></td> 
</tr>
<tr> 
    <td>postcode</td>
    <td>MANDALA</td>
    <td></td> 
</tr>
<tr> 
    <td>town</td>
    <td>MANDALA</td>
    <td></td> 
</tr>
<tr> 
    <td>cashierId</td>
    <td>Header.cashierId</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSubType</td>
    <td>?</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalesFlag</td>
    <td>1 if Header.transactionType = "00"</td>
    <td></td> 
</tr>
<tr> 
    <td>trxScanNbr</td>
    <td># Item where Item.OField = 0</td>
    <td></td> 
</tr>
<tr> 
    <td>trxScanTime</td>
    <td></td>
    <td></td> 
</tr>
<tr> 
    <td>trxCashCollectTime</td>
    <td>Header.paymentDuration</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSupModeNbr</td>
    <td># ManagerOverride</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSupModeTime</td>
    <td></td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalUnitQtyCancel</td>
    <td># Item where Item.cancelPressed = true</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalUnitQtyForcedPce</td>
    <td># Item where Item.enteredPrice = true</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalAmtWtaxCancel</td>
    <td>Sum(Item.salAmtWtax) where Item.cancelPressed = true</td>
    <td></td> 
</tr>
<tr> 
    <td>trxSalAmtWtaxForcedPce</td>
    <td>Sum(Item.salAmtWtax) where Item.enteredPrice = true</td>
    <td></td> 
</tr>
<tr> 
    <td>trxVatAmt</td>
    <td></td>
    <td></td> 
</tr>
<tr> 
    <td>trxOtherTaxAmt</td>
    <td></td>
    <td></td> 
</tr>
</table>

***

### TrxLine

<table>
<tr>
<th>Ticket object</th><th>TLog object</th><th>Comments</th>
</tr>
<tr> <td>recSrc</td>
     <td>?</td>
     <td></td>
</tr>
<tr> 
    <td>trxLineNum</td>
    <td>Item counter</td>
    <td></td>
</tr>
<tr> 
    <td>trxType</td>
    <td>R if Item.TField in (2,5)<br>
        A if Item.TField in (8)<br>
        else S
    </td>
    <td></td>
</tr>

<tr> 
    <td>trxDatetime</td>
    <td>Header.timestamp</td>
    <td></td>
</tr>
<tr> 
    <td>barcode</td>
    <td>Item.barcode transcoded</td>
    <td></td>
</tr>
<tr> 
    <td>trxBarcode</td>
    <td>Item.barcode</td>
    <td></td>
</tr>
<tr> 
    <td>trxItemDesc</td>
    <td>store referential (file IT)</td>
    <td></td>
</tr>
<tr> 
    <td>trxStructureKey</td>
    <td>Item.department</td>
    <td></td>
</tr>
<tr> 
    <td>salUnitQty</td>
    <td>Item.unitQuantity</td>
    <td></td>
</tr>
<tr> 
    <td>salUnitQtyWeight</td>
    <td>ItemExt.qtyEntered</td>
    <td></td>
</tr>
<tr> 
    <td>salAmtWtax</td>
    <td>Item.salAmtWtax</td>
    <td></td>
</tr>
<tr> 
    <td>salAmtXtax</td>
    <td></td>
    <td></td>
</tr>
<tr> 
    <td>spceWtax</td>
    <td>Item.singlePriceWithTaxes</td>
    <td></td>
</tr>
<tr> 
    <td>rwdAmtWtax</td>
    <td>Sum(ACOAdvMonetary) for this barcode</td>
    <td></td>
</tr>
<tr> 
    <td>vatAmt</td>
    <td></td>
    <td></td>
</tr>
<tr> 
    <td>vatPct</td>
    <td>store referential (file OP)</td>
    <td></td>
</tr>
<tr> 
    <td>otherTaxAmt</td>
    <td>?</td>
    <td></td>
</tr>
<tr> 
    <td>lineTypeKey</td>
    <td>?</td>
    <td></td>
</tr>
<tr> 
    <td>lineTypeValue</td>
    <td>?</td>
    <td></td>
</tr>
<tr> 
    <td>productKey</td>
    <td>?</td>
    <td></td>
</tr>
<tr> 
    <td>productDesc</td>
    <td>?</td>
    <td></td>
</tr>
<tr> 
    <td>ubKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>ubDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>subClassKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>subClassDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>classKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>classDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>grpClassKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>grpClassDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>departmentKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>departmentDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>sectorKey</td>
    <td>Mandala</td>
    <td></td>
</tr>
<tr> 
    <td>sectorDesc</td>
    <td>Mandala</td>
    <td></td>
</tr>
</table>

***
