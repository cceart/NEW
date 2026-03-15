import unreal
import math

# 步骤3的公式函数（复用）
def catenary_point(start_point: unreal.Vector, end_point: unreal.Vector, t: float, sag_factor: float) -> unreal.Vector:
    dx = end_point.x - start_point.x
    mid_x = (start_point.x + end_point.x) / 2
    a = dx * sag_factor
    x = start_point.x + dx * t
    rel_x = x - mid_x
    cosh_val = math.cosh(rel_x / a)
    z = a * cosh_val + (start_point.z + end_point.z)/2 - a * math.cosh(dx/(2*a))
    return unreal.Vector(x, start_point.y, z)

# 生成单个Cube的函数（复用之前的极简版）
def spawn_staticmesh(x, y, z):
    static_mesh = unreal.EditorAssetLibrary.load_asset('/Engine/BasicShapes/Cube.Cube')
    cube_actor = unreal.EditorLevelLibrary.spawn_actor_from_class(unreal.StaticMeshActor, unreal.Vector(x, y, z), unreal.Rotator(0,0,0))
    sm_component = cube_actor.get_component_by_class(unreal.StaticMeshComponent)
    sm_component.set_static_mesh(static_mesh)

# 业务逻辑：删除旧Actor → 用悬链公式生成10个Cube模拟电线
def spawn_catenary_cubes():
    # 1. 先删除旧Actor（清空场景）
    all_actors = unreal.EditorLevelLibrary.get_all_level_actors()
    for actor in all_actors:
        unreal.EditorLevelLibrary.destroy_actor(actor)
    
    # 2. 定义悬链线的起点/终点（业务参数）
    start = unreal.Vector(-1000, 0, 500)  # 左端点
    end = unreal.Vector(1000, 0, 500)    # 右端点
    sag_factor = 0.3  # 垂落程度
    point_count = 10  # 生成10个Cube
    
    # 3. 用悬链公式计算所有点的坐标
    catenary_points = []
    for i in range(point_count):
        t = i / (point_count - 1)  # t∈[0,1]，均分10个点
        point = catenary_point(start, end, t, sag_factor)
        catenary_points.append(point)
    
    # 4. 生成Cube（落地到UE场景）
    for point in catenary_points:
        spawn_staticmesh(point.x, point.y, point.z)

# 执行代码
spawn_catenary_cubes()
