Welcome to the automotive wiki!

### Issue#72 summary table

1. API style
<table>
    <tr>
        <td>Choices</td>
        <td>Pros</td>
        <td>Cons</td>
    </tr>
    <tr>
        <td>subscribe() style<br>(Current style)</td>
        <td>- Posible to disable by 'unsubscribe'. <br>- Can save CPU, memory consumption?</td>
        <td>- 'Subscribe' is not common style. <br>No good reputation for developers. </td>
    </tr>
    <tr>
        <td>onchange, ondata style<br>(Suggested from Generic Sensor API)</td>
        <td>- Common style. Developers are familiar to this. </td>
        <td>- No way to unsubscribe? <br>(or just set onchange = null and then garbagecollected?)<br>- Only one callback function can be added? </td>
    </tr>
</table>


2. Interface grouping (encapsulation)
<table>
    <tr>
        <td>Choices</td>
        <td>Pros</td>
        <td>Cons</td>
    </tr>
    <tr>
        <td>Current style</td>
        <td>- Possible to get group of values by one get()/subscribe(). <br>- Easy to use when only coarse values are needed. </td>
        <td>- Not possible to get()/subscibe() by only one attribute. <br>- Not possible to set different interval/threshold to attributes  </td>
    </tr>
    <tr>
        <td> Separated style.  </td>
        <td>- Possible to get()/subscribe() by only one attribute. <br>- Possible to set different interval/threshold  to each attribute </td>
        <td>- Need to set get()/subscribe() for each attributes one by one.</td>
    </tr>
</table>


3. Other topics
<table>
    <tr>
        <td>Choices</td>
        <td>Pros</td>
        <td>Cons</td>
    </tr>
    <tr>
        <td> Using Constructor <br> (e.g. var door = new Vehicle.Door() )</td>
        <td>- Modern style.<br>- Flexible to use.</td>
        <td>- Memory consumption? </td>
    </tr>
    <tr>
        <td>   </td>
        <td>-  </td>
        <td>-  </td>
    </tr>
</table>


