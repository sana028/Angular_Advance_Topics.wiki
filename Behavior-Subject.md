Behavior Subject

=> Behavior subject is a rxjs subject which will store and emit the latest value .
=> it need to initialize the state.
=> it store the latest data and when ever user subscribe even after data emit still it shares the latest data to new subscriber.


cons:
1.aware of change detection.
2.don't mutate the data directly if we do it will update the data for the referenced objects also through interface.