
Here is an example of creating GIF of KT simulation results.

```julia
"""
    draw_gif_result(time, x, y, ψ, shape, file_path, [, interval, fps]) -> gif

Draw the gif animation from simulation result.
"""
function draw_gif_result(time, x, y, ψ, shape, file_path; interval = 10, fps = 100)
    anim = @animate for i = 1:interval:length(time)
        plot(
            x,
            y,
            label = "",
            xlabel = "x [m]",
            ylabel = "y [m]",
            linestyle = :dot,
            aspect_ratio = :equal,
        )
        ship = square(x[i], y[i], shape, ψ[i])
        plot!(Shape(ship[1], ship[2]), label = "")
        scatter!(
            [x[i]],
            [y[i]],
            seriestype = :scatter,
            title = "time = $(time[i])",
            label = "",
        )
    end
    gif(anim, file_path, fps = fps)
end

function rotate_pos(pos, angle)
    rotate_matrix = [cos(angle) -sin(angle); sin(angle) cos(angle)]
    rotate_matrix * pos
end

function square(center_x, center_y, shape, angle)
    square_xy = [
        rotate_pos([shape[1], shape[2]] / 2, angle) + [center_x, center_y],
        rotate_pos([-shape[1], shape[2]] / 2, angle) + [center_x, center_y],
        rotate_pos([-shape[1], -shape[2]] / 2, angle) + [center_x, center_y],
        rotate_pos([shape[1], -shape[2]] / 2, angle) + [center_x, center_y],
    ]
    xy = hcat(square_xy...)
    [xy[1, :], xy[2, :]]
end
```

```julia
K_log = 0.155  # [1/s]
T_log = 80.5  # [s]
u0 = 10 * (1852.0 / 3600)  # [m/s] (knot * 1852/3600)
duration = 50  # [s]
sampling = 1000
time_list = range(0.0, stop = duration, length = sampling)
Ts = 50.0
δ_list = 10.0 * pi / 180.0 * sin.(2.0 * pi / Ts * time_list) # [rad]
kt_results = kt_simulate(K_log, T_log, time_list, δ_list)
r, δ = kt_results
u = u0 * ones(Float64, length(time_list))
v = zeros(Float64, length(time_list))
x, y, ψ = calc_position(time_list, u, v, r)

test_result_file_name = "test_kt.gif"
shape = [20, 5]
draw_gif_result(time_list, x, y, ψ, shape, test_result_file_name, fps = 5000)
```