# Wall touch
***

### Autonomous wall touch


### Manual approach for touch controller testing

This can be used to test the contact controller to check its stability. The node code can be found in the `dtu_controller/src/contactController_w_rod_test_node.cpp`.

`roslaunch dtu_controller contact_controller_w_rod_test.launch`

The node checks the switch on the rod to determine when the wall is touched. While in F-mode the pilot flies the drone into the wall. When the switch engages the contact controller takes over control of the drone and stays in contact with the wall. It will stay there until the pilot pitches away from the wall with the remote. Pitching away will level the drone to 0 degrees and then gives control back to the pilot and the process can be retried. If contact fails(switch isn't pressed more) the pilot will also receive control.