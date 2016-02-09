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
        <td>- Possible to disable by 'unsubscribe'. <br>- Can save CPU, memory consumption?</td>
        <td>- 'Subscribe' is not common style. <br>No good reputation for developers. </td>
    </tr>
    <tr>
        <td><a href=https://dom.spec.whatwg.org/#introduction-to-dom-events>Event-based</a><br>(Suggested from Generic Sensor API, DOM events, etc.)</td>
        <td>- Common style. Developers are familiar to this. </td>
        <td>- Unsubscribe using either <a href=https://dom.spec.whatwg.org/#dom-eventtarget-removeeventlistener><code>EventTarget.removeEventListeners()</code></a>) or setting eventhandler (e.g. <code>onchange</code> to <code>null</code>)<br>- Multiple callback supported using <a href=https://dom.spec.whatwg.org/#dom-eventtarget-addeventlistener><code>EventTarget.addEventListeners()</code></a></td>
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
        <td>Current style <br>(e.g. Fuel.subscribe())</td>
        <td>- Possible to get group of values by one get()/subscribe(). <br>- Easy to use when only coarse values are needed. </td>
        <td>- Not possible to get()/subscibe() by only one attribute. <br>- Not possible to set different interval/threshold to attributes  </td>
    </tr>
    <tr>
        <td> Separated style. <br>(e.g. something like Fuel.level.subscirbe()) </td>
        <td>- Possible to get()/subscribe() by only one attribute. <br>- Possible to set different interval/threshold  to each attribute </td>
        <td>- Need to set get()/subscribe() for each attributes one by one.</td>
    </tr>
</table>


3. Constructor or not
<table>
    <tr>
        <td>Choices</td>
        <td>Pros</td>
        <td>Cons</td>
    </tr>
    <tr>
        <td> Current style <br> (e.g. navigator.vehicle.door.subscribe()) </td>
        <td>- Simple and at least usable. </td>
        <td>- Not modern. Not flexible. <br>- Global name space pollution? </td>
    </tr>
    <tr>
        <td> Using Constructor <br> (e.g. var door = new Vehicle.Door() )</td>
        <td>- Modern style.<br>- Flexible to use.</td>
        <td>- Memory consumption? </td>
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
        <td>  </td>
        <td>-  </td>
        <td>-  </td>
    </tr>
    <tr>
        <td>  </td>
        <td>-  </td>
        <td>-  </td>
    </tr>

</table>



