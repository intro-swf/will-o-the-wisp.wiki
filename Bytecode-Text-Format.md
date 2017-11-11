This project uses a text representation of ActionScript bytecode inspired by [https://developer.mozilla.org/en-US/docs/WebAssembly/Understanding_the_text_format the WebAssembly text format].

`movie.play`
`movie.stop`
`frame.goto_const 100`
`frame.goto_name "frame"`
`frame.goto_next`
`frame.goto_previous`
`url.get "url" "target"`
`movie.toggle_quality`
`sound.stop`
`frame.wait_for 100 $jump_if_not_loaded`
`set_target "spinner"`

Stack Operations

`f32.const 0.3` [+1]
`str.const "hello"` [+1]
`pop` [-1]
`f32.add` [-2 +1]
`f32.sub` [-2 +1]
`f32.mul` [-2 +1]
`f32.div` [-2 +1]
`f32.eq_0_1` [-2 +1]
`f32.eq_bool` [-2 +1]
`f32.lt_0_1` [-2 +1]
`f32.lt_bool` [-2 +1]
`f32.and_0_1` [-2 +1]
`f32.and_bool` [-2 +1]
`f32.or_0_1` [-2 +1]
`f32.or_bool` [-2 +1]
`f32.not_0_1` [-1 +1]
`f32.not_bool` [-1 +1]
`str.eq_0_1` [-2 +1]
`str.eq_bool` [-2 +1]
`str.len` [-1 +1]
`str.concat` [-2 +1]
`str.sub` [-3 +1]
`str.lt` [-2 +1]
