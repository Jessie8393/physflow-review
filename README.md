# PhysFlow 复现代码文件说明
| 文件 | 说明 | 是否做出修改 |

| simulation.py | 主程序：加载 3DGS 模型、初始化 MPM 物理仿真、逐帧渲染并优化物理参数 | 是 |

| utils/camera_view_utils.py | 读取 cameras.json，计算相机位置和旋转，构造渲染用的相机 | 是 |

| utils/render_utils.py | 设置光栅化参数，初始化渲染器 | 否 |

| utils/transformation_utils.py | 点云坐标变换：归一化、旋转、逆变换回世界坐标 | 否 |

| gs/scene/cameras.py | 3DGS 相机类：世界坐标与相机坐标转换、投影矩阵 | 否 |

| gs/utils/graphics_utils.py | 图形学工具函数：投影矩阵、焦距转 FOV 等 | 否 |

| config/pulling_config.json | 物理仿真参数：材料、时间步、边界力、相机开关 | 是 |

| cameras/cameras.json | 63 帧相机标定：旋转、位置、焦距、分辨率 | 是 |

| cameras/poses_bounds.npy | 原始 LLFF 格式的相机位姿数据 | 否 |
