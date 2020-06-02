# Prerequisites
You need a ROSBag file recorded from a Nissan Leaf vehicle. Ensure you have messages from the following topics:
- vehicle_status
- Pose source from GNSS sensors
- Some pose topic to refer the generated odometry to

# Play bag
The bag must be replayed consistently:
- TF is not required, it can be generated explicitly.
- Ensure the clock is supported by the bag
- You can loop the bag
Issue the following command:
```bash
rosbag play NDT_testv1_2020-05-21-11-18.bag --l --clock
```
If you recorded TF, use the following command
```bash
rosbag play NDT_testv1_2020-05-21-11-18.bag --l --clock /tf:=/tf_dev_null
```
You can run simply with __rosrun__, if you want to use the default parameters (wheelbase 2.7, track width 1.5):
```bash
rosrun szenergy_kinematic_model szenergy_kinematic_model_node
```
Or you can create your own launch file with specific vehicle parameters.