This project uses a text representation of ActionScript bytecode inspired by [the WebAssembly text format](https://webassembly.github.io/spec/text/index.html).

    (Action bool_mode=number
      ;; line comment
      (; long comment ;)

      (; SWF3 actions ;)
      GotoFrame 123 ;; u8(0x81) u16(2) u16(123)
      GetURL "url" "target" (;
        u8(0x83)
        u16(sizeof("url" '\0' "target" '\0'))
        "url" '\0' "target" '\0'
      ;)
      NextFrame     ;; u8(0x04)
      PreviousFrame ;; u8(0x05)
      Play          ;; u8(0x06)
      Stop          ;; u8(0x07)
      ToggleQuality ;; u8(0x08)
      StopSounds    ;; u8(0x09)
      WaitForFrame 100 5 ;; u8(0x8A) u16(3) u16(100) u8(5)
      SetTarget "target" ;; u8(0x8B) u16(sizeof("target" '\0')) "target" '\0'
      GotoLabel "label" ;; u8(0x8C) u16(sizeof("label" '\0')) "label" '\0'
    )

# Stack Operations

##### f32.const 0.3 [+1]
`u8(0x96) u8(1) f32(0.3)`
##### str.const "hello"` [+1]
`u8(0x96) u8(0) "hello" '\0'`
##### pop [-1]
`u8(0x17)`
##### f32.add [-2 +1]
`u8(0x0A)`
##### f32.sub [-2 +1]
`u8(0x0B)`
##### f32.mul [-2 +1]
`u8(0x0C)`
##### f32.div [-2 +1]
`u8(0x0D)`
##### f32.eq_0_1 [-2 +1]
`u8(0x0E)`
##### f32.eq_bool [-2 +1]
`u8(0x0E)`
##### f32.lt_0_1 [-2 +1]
`u8(0x0F)`
##### f32.lt_bool [-2 +1]
`u8(0x0F)`
##### f32.and_0_1 [-2 +1]
`u8(0x10)`
##### f32.and_bool [-2 +1]
`u8(0x10)`
##### f32.or_0_1 [-2 +1]
`u8(0x11)`
##### f32.or_bool [-2 +1]
`u8(0x11)`
##### f32.not_0_1 [-1 +1]
`u8(0x12)`
##### f32.not_bool [-1 +1]
`u8(0x12)`
##### str.eq_0_1 [-2 +1]
`u8(0x13)`
##### str.eq_bool [-2 +1]
`u8(0x13)`
##### str.len [-1 +1]
`u8(0x14)`
##### str.concat [-2 +1]
`u8(0x21)`
##### str.sub [-3 +1]
`u8(0x15)`
##### str.lt [-2 +1]
`u8(0x29)`
##### wstr.len [-1 +1]
`u8(0x31)`
##### wstr.sub [-3 +1]
`u8(0x35)`
##### str.parse/f32 [-1 +1]
`u8(0x1B)`
##### str.decode/f32 [-1 +1]
`u8(0x32)`
##### f32.encode/str [-1 +1]
`u8(0x33)`
##### wstr.decode/f32 [-1 +1]
`u8(0x36)`
##### f32.encode/wstr [-1 +1]
`u8(0x37)`
