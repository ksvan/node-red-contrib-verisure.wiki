# Ideas for how to use this
Currently the package is meant for integration in a smarthouse context. In my setup, node-red pulls every minute to check the state of Verisure. It will then change my smarthouse solution to either "home" or "away" mode based on alarm state.
* DISARMED > Home mode
* ARMED_STAY > Home mode
* ARMED_AWAY > Away mode

This lets me only turn on the alarm with my doorlock when i leave and node-red will handle the rest. (And node-red also changes my house ventilation when my smarthouse solution changes mode)