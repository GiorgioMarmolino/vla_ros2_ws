git clone <repo-principale>
cd vla_ros2_ws

mkdir -p src

vcs import src < vla.repos

rosdep install --from-paths src --ignore-src -r -y
colcon build
