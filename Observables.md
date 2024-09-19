Welcome to the Angular_Advance_Topics wiki! 

1.Observables

 => Observables are used to observe the  data stream asynchronously or synchronously .

 => until user subscribe the observer the data fetching of any api call or calling observable implementation is not going start.

 => after subscribing the we will get the data.

 => observable are update the data  to subscriber when ever is there any update on the data.

 => with observables we have some built in functions like map, debounceTime, mergemap etc.

 => after using that we need to unsubscribe the observable it will make the component don't call the observable when the component is unmount stage.

 =>Observables emits multiple values it is different than promise.
 
cons:
1.aware of change detection.
2.don't mutate the data directly if we do it will update the data for the referenced objects also through interface.


