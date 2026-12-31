# 고정 타임스텝: 게임 루프에서 물리와 렌더 프레임레이트 분리

프레임레이트는 화면을 초당 몇 번 그리는지다. 물리 시뮬레이션은 보통 그와 별개로 일정한 간격(dt)마다 돌린다. 이 간격을 고정 타임스텝(fixed timestep)이라고 한다. 매 프레임 실제로 걸린 시간을 그대로 물리 계산에 넣으면, 같은 입력이라도 프레임레이트에 따라 결과가 달라진다. 이유부터 짚어 둔다.

## 매 프레임 dt를 그대로 넣으면

물리 엔진 대부분이 기본으로 쓰는 반암시적 오일러(semi-implicit Euler)는 두 줄이다.

```c
v += a * dt;
x += v * dt;
```

결과가 dt에 의존한다. dt가 1/60일 때와 1/30일 때 같은 점프가 같은 높이로 뜨지 않는다. v0 = 10 m/s, g = 9.81 m/s^2로 위로 던진 경우를 반암시적 오일러로 계산하면 이렇다.

| dt | 최고점까지 스텝 수 | 최고점 |
| --- | --- | --- |
| 1/60 s | 61 | 약 5.01 m |
| 1/30 s | 30 | 약 4.93 m |
| 연속 해 | - | 약 5.10 m |

한 번의 점프에서 8 cm가량 차이 난다. 매 프레임 시간이 조금씩 다른 실제 게임에서는 반대로 dt가 아주 작아지면 연속 해에 가까워지고, 프레임이 튀는 순간에는 그 반대로 간다. Glenn Fiedler의 "Fix Your Timestep!"은 dt가 커질 때의 증상을 단계 별로 적어 두었다. 프레임레이트에 따라 게임이 미묘하게 다르게 느껴지는 정도부터, 스프링 시뮬레이션이 무한대로 발산하거나, 빠른 물체가 벽을 통과(tunneling)하고 캐릭터가 바닥을 뚫고 떨어지는 수준까지 간다. dt를 1/10, 1초, 10초로 키우면 언젠가는 반드시 깨진다. 적분 방법을 바꿔도 dt에 대한 의존 자체는 남는다.

Unity 매뉴얼도 같은 얘기를 한다. `Time.maximumDeltaTime`으로 프레임 시간을 자르지 않으면, `Time.deltaTime`으로 움직이는 물체가 한 프레임에 제한 없이 멀리 가서 벽 같은 장애물을 그냥 통과할 수 있다고 적어 두었다. 그래서 Unity는 기본값 0.3333333초(1/3초)로 프레임 delta를 잘라 둔다.

## 누산기(accumulator) 루프

렌더는 프레임마다 하되, 시뮬레이션은 dt 단위로만 전진시킨다. 렌더가 생산한 시간을 누산기에 쌓아 두고, dt가 모일 때마다 꺼내 쓰는 식이다.

```c
const double dt = 1.0 / 60.0;
double accumulator = 0.0;
double current = now();

while (!quit) {
    double next = now();
    double frameTime = next - current;
    current = next;

    // 프레임이 크게 튀었을 때(파일 로딩, GC 등) 밀린 시간을 몰아서 시뮬레이션하지 않도록 상한을 둔다.
    if (frameTime > 0.25)
        frameTime = 0.25;

    accumulator += frameTime;

    // 남은 시간이 dt보다 작으면 이번 프레임엔 한 스텝도 안 돈다.
    while (accumulator >= dt) {
        step(dt);
        accumulator -= dt;
    }

    render();
}
```

dt가 모자라면 한 프레임에 0스텝, 60fps 화면에서 시뮬레이션이 50Hz면 5프레임에 한 번은 2스텝을 돈다. dt가 무조건 일정한 값이라 결과가 렌더 속도와 분리된다.

남은 시간을 버리지 않고 다음 프레임으로 넘기는 게 포인트다. 남은 시간을 `min(frameTime, dt)`로 잘라서 그때그때 소진하는 반고정(semi-fixed) 방식도 있는데, 이러면 dt가 매번 똑같지 않아서 부동소수점 오차만큼 결과가 달라진다. 결정론적 락스텝(deterministic lockstep)처럼 같은 입력에 정확히 같은 결과가 나와야 하는 경우엔 누산기로 dt를 고정하는 쪽이 맞다.

## 스파이럴 오브 데스

누산기에 시간이 쌓이는데 시뮬레이션이 그 시간을 실제로 소화하지 못하면, 밀린 만큼 더 많은 스텝을 돌려야 하고, 그러느라 프레임이 더 느려지고, 다시 시간이 더 쌓인다. 물리 연산이 실시간보다 느려지는 순간 무한히 나빠지는 이 고리를 spiral of death라 부른다.

막는 방법은 두 가지다.

- 시뮬레이션 한 스텝이 dt보다 훨씬 빠르게 끝나도록 여유를 남긴다.
- 한 프레임에 돌릴 최대 스텝 수를 제한한다. 그러면 부하가 걸릴 때 시뮬레이션이 따라가지 못하고 게임 전체가 살짝 느려진다. 스파이럴보다는 이쪽이 낫다.

엔진들의 기본값이 이 제한을 구현해 두고 있다.

| 엔진 | 설정 | 기본값 | 하는 일 |
| --- | --- | --- | --- |
| Unity | Maximum Allowed Timestep (`Time.maximumDeltaTime`) | 0.3333333 s | 이 시간까지는 밀린 FixedUpdate를 몰아서 따라잡고, 그 이상은 시뮬레이션 시간을 조금 느리게 흘려보낸다 |
| Godot | `physics/common/max_physics_steps_per_frame` | 8 | 렌더 프레임당 물리 틱 수 상한. 기본 틱 60Hz 기준으로 렌더가 7.5fps 아래로 떨어지면 게임이 느려진다 |
| Godot | `physics/common/physics_ticks_per_second` | 60 | 고정 틱 빈도. CPU 사용량이 틱 레이트에 거의 비례한다 |
| Unity | Fixed Timestep (`Time.fixedDeltaTime`) | 0.02 s (50Hz) | FixedUpdate가 한 번에 전진하는 게임 시간 |
| Unreal | Max Physics Delta Time | (프로젝트 설정) | 한 번의 시뮬레이션 스텝이 가질 수 있는 최대 시간. 엔진 틱보다 작으면 물리가 의도적으로 느려지면서 안정성을 얻는다 |

Unity 매뉴얼의 예를 보면 0.01초(100Hz) 고정 스텝에서 38fps로 돌면 한 프레임에 FixedUpdate가 3번씩 돌기도 한다. 프레임레이트가 고정 스텝보다 높을 때는 FixedUpdate가 아예 안 도는 프레임도 생긴다(0.02초 스텝, 128fps면 2~3프레임에 한 번).

Godot은 틱 레이트가 30 아래로 내려가면 물리 동작 자체가 무너질 수 있다고 문서에 적어 두었고, 빠른 물체가 있는 레이싱 게임은 60보다 올리는 걸 권한다. Unity도 스텝을 작게 하면 정확하고 안정적이지만 CPU를 더 쓰고, 크게 하면 터널링이나 떨림이 생긴다고 정리해 둔다.

## 남은 시간 보간

누산기 루프에는 부작용이 하나 있다. 매 렌더 프레임마다 accumulator에 dt보다 작은 나머지가 남는데, 이건 "다음 물리 스텝까지 남은 시간"이다. 즉 화면은 항상 현재 물리 상태보다 최대 한 스텝 뒤처진 시점을 그린다. 60fps 화면에 50Hz 물리는 배수가 안 맞아서 한 스텝 때마다 화면이 살짝 튀는 게 보인다.

`alpha = accumulator / dt`로 직전 상태와 현재 상태를 섞으면 그 튐이 사라진다.

```c
State previous, current;

while (!quit) {
    // ...
    accumulator += frameTime;
    while (accumulator >= dt) {
        previous = current;
        step(dt);
        accumulator -= dt;
    }

    // alpha는 0~1. 0이면 방금 스텝을 마친 상태, 1에 가까우면 다음 스텝 직전이다.
    double alpha = accumulator / dt;
    State state = mix(previous, current, alpha); // 회전은 쿼터니언 slerp
    render(state);
}
```

대가로 화면이 물리보다 한 스텝만큼 늦게 따라온다. 레퍼런스 구현은 Glenn Fiedler 글의 마지막 코드가 이 형태다.

## 엔진별로 어떻게 굴러가나

### Unity

- 물리와 `FixedUpdate`는 고정 간격으로 돈다. `FixedUpdate`는 프레임당 0번, 1번, 여러 번 불릴 수 있고, `Update`는 렌더 프레임마다 한 번이다. 힘을 가하거나 Rigidbody를 다루는 코드는 `FixedUpdate`에 둔다.
- 프레임이 느리면 밀린 고정 스텝을 다음 프레임에 몰아서 실행한다. 그 몰아치기에도 상한이 `maximumDeltaTime`이고, 넘으면 물리가 살짝 느려지는 대신 따라잡기를 포기한다.
- 렌더 보간은 Rigidbody의 Interpolation 설정이 한다. 기본은 None이다.
  - Interpolate: 직전 두 물리 스텝의 자세로 현재 프레임의 자세를 계산한다. 정확하지만 한 물리 스텝만큼 늦게 보인다. 속도가 변하거나 다른 물리 요소의 영향을 받는 물체에 맞다.
  - Extrapolate: 현재 속도로 다음 스텝 자세를 예측한다. 빠르게 움직이면 콜라이더를 한 프레임 뚫고 나갔다가 다음 스텝에 되돌아오는 게 보일 수 있다. 등속이고 정확도가 덜 중요한 경우에만 쓰라고 적혀 있다.
  - 보간을 켜면 물리 시스템이 Rigidbody의 transform을 소유한다. 스크립트에서 직접 transform을 옮겼다면 `Physics.SyncTransforms`를 불러야 한다.
- 카메라가 따라가는 캐릭터·차량에는 Interpolate를 권하고, 그 밖의 Rigidbody에는 끄라고 한다.

### Unreal

- UE5는 가변 프레임레이트로 돌고, 그 위에서 물리만 작은 고정 스텝에 가깝게 돌리려고 substep을 쓴다. Project Settings > Engine > Physics > Framerate에 모여 있다.
- Substepping을 켜면 프레임 시간을 Max Substep Delta Time 이하가 되도록 쪼갠다. 문서 예시로, 한 스텝이 0.05초이고 Max Substep Delta Time이 0.025면 2개의 substep으로 나뉜다. 반대로 한 스텝이 2초처럼 길면 0.025로는 80개가 되니, Max Substeps 값으로 균등 분할한다. 상한은 Max Substeps, 스텝 전체의 상한은 Max Physics Delta Time이다.
- substep은 사용자 코드에 숨겨져 있어서 엔진이 알아서 보정한다. 한 프레임에 힘을 한 번 가했는데 내부에서 N번 쪼개졌다면 N개 substep에 걸쳐 힘을 나눠 적용하고, 목표 위치를 지정했다면 substep마다 보간한다.
- 충돌 콜백은 마지막 substep이 끝날 때까지 미뤄 두고 큐에 쌓는다. 그래서 같은 충돌에 대해 한 프레임에 콜백이 여러 번 올 수 있다. A와 B가 부딪혀 튕기면 같은 프레임에 겹침 콜백과 겹침 해제 콜백이 둘 다 오는 식이다.
- 문서에서는 Substepping을 아직 experimental/작업 중으로 표시하고, 모바일은 지원하지 않는다고 적어 두었다. 별도로 Tick Physics Async(고정 크기 Async Fixed Time Step Size)도 experimental로 있다.

### Godot

- `physics/common/physics_ticks_per_second` 기본 60. `_physics_process(delta)`가 이 틱마다 돈다. `_process`는 렌더 프레임마다 돈다.
- `physics/common/max_physics_steps_per_frame` 기본 8. 위에서 본 대로 틱 60Hz면 렌더 7.5fps 미만에서 게임이 느려진다. 틱 레이트를 크게 올렸다면 이 값도 같이 올려야 한다.
- `physics/common/physics_interpolation`은 기본 false다. 켜면 렌더러가 물체(물리·비물리 모두)의 transform을 직전 틱과 현재 틱 사이에서 보간한다. 틱 레이트를 60의 배수가 아닌 값으로 바꿨을 때 생기는 떨림이 사라진다.
- 보간을 켜면 `physics_jitter_fix`(기본 0.5)는 자동으로 꺼진다. 두 방식이 같이 못 쓴다.
- 보간을 쓸 거면 이동·입력 반응·AI 같은 게임 로직을 `_process`가 아니라 `_physics_process`로 옮겨야 한다. 물리 틱 밖에서 transform을 옮기면 보간 위치가 틀어져 떨린다. 순간이동(리스폰, 레벨 시작)을 할 때는 `reset_physics_interpolation()`을 불러야 그 자리에서 튀지 않는다.

## 정리

- 이동, 충돌, 판정처럼 결과가 쌓이는 로직은 고정 스텝 함수에 둔다. 입력은 렌더 프레임마다 받아 두고 물리 스텝에서 소비하거나 버퍼링한다.
- 화면에 보이는 물리 물체는 직전 두 스텝 사이를 보간한다. 카메라, 이펙트, UI는 렌더 프레임마다 돌린다.
- 프레임당 최대 스텝 수는 항상 제한한다. 부하가 걸리면 시뮬레이션이 조금 느려지는 쪽이 스파이럴보다 낫다.
- 락스텝이나 리플레이로 같은 결과를 재현해야 하면 dt, 스텝 순서, 연산 순서까지 고정한다. 남은 시간을 dt로 잘라 쓰는 반고정 방식은 부동소수점 오차 때문에 정확히 같은 결과를 보장하지 않는다.

## 참고

- Glenn Fiedler (Gaffer On Games), Fix Your Timestep!: https://gafferongames.com/post/fix_your_timestep/
- Unity Manual, Fixed updates (6000.7): https://docs.unity.com/en-us/engine/6000.7/manual/scripting/managing-time-and-frame-rate/fixed-updates
- Unity Manual, Handling variation in time (6000.7): https://docs.unity.com/en-us/engine/6000.7/manual/scripting/managing-time-and-frame-rate/time-handling-variations
- Unity Scripting API, Time.fixedDeltaTime: https://docs.unity3d.com/ScriptReference/Time-fixedDeltaTime.html
- Unity Manual, Set fixed timestep to optimize physics simulation frequency: https://docs.unity3d.com/Manual/physics-optimization-cpu-frequency.html
- Unity Manual, Apply interpolation to a Rigidbody: https://docs.unity.com/en-us/engine/7000.0/manual/physics-section/physics-overview/rigidbody/rigidbody-interpolation
- Unreal Engine Documentation, Physics Sub-Stepping: https://dev.epicgames.com/documentation/unreal-engine/physics-substepping-in-unreal-engine
- Unreal Engine Documentation, Physics Settings in the Unreal Engine Project Settings: https://dev.epicgames.com/documentation/unreal-engine/physics-settings-in-the-unreal-engine-project-settings
- Godot Documentation, ProjectSettings (physics/common/*): https://docs.godotengine.org/en/stable/classes/class_projectsettings.html
- Godot Documentation, Using physics interpolation: https://docs.godotengine.org/en/stable/tutorials/physics/interpolation/using_physics_interpolation.html
