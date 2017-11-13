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
      WaitForFrame skip=5 100 ;; u8(0x8A) u16(3) u16(100) u8(5)
      SetTarget "target" ;; u8(0x8B) u16(sizeof("target" '\0')) "target" '\0'
      GotoLabel "label" ;; u8(0x8C) u16(sizeof("label" '\0')) "label" '\0'

      (; SWF4 actions ;)
      Add ;; [-2 +1] u8(0x0A)
      Subtract ;; [-2 +1] u8(0x0B)
      Multiply ;; [-2 +1] u8(0x0C)
      Divide ;; [-2 +1] u8(0x0D)
      WaitForFrame2 skip=5 ;; [-1] u8(0x8D) u8(5)
      Equals ;; [-2 +1] u8(0x0E)
      Less ;; [-2 +1] u8(0x0F)
      And ;; [-2 +1] u8(0x10)
      Or ;; [-2 +1] u8(0x11)
      Not ;; [-1 +1] u8(0x12)
      StringEquals ;; [-2 +1] u8(0x13)
      StringLength ;; [-1 +1] u8(0x14)
      StringExtract ;; [-3 +1] u8(0x15)
      Push "string" ;; [+1] u8(0x96) u8(0) "string" '\0'
      Push 0.5 ;; [+1] u8(0x96) u8(1) f32(0.5)
      Pop ;; [-1] u8(0x17)
      ToInteger ;; [-1 +1] u8(0x18)
      GetVariable ;; [-1 +1] u8(0x1C)
      SetVariable ;; [-2] u8(0x1D)
      SetTarget2 ;; [-1] u8(0x20)
      StringAdd ;; [-2 +1] u8(0x21)
      GetProperty ;; [-2 +1] u8(0x22)
      SetProperty ;; [-3] u8(0x23)
      CloneSprite ;; [-3] u8(0x24)
      RemoveSprite ;; [-1] u8(0x25)
      Trace ;; u8(0x26)
      StartDrag ;; u8(0x27)
      EndDrag ;; u8(0x27)
      StringLess ;; u8(0x29)
      RandomNumber ;; u8(0x30)
      MBStringLength ;; u8(0x31)
      CharToAscii ;; u8(0x32)
      AsciiToChar ;; u8(0x33)
      GetTime ;; u8(0x34)
      MBStringExtract ;; u8(0x35)
      MBCharToAscii ;; u8(0x36)
      MBAsciiToChar ;; u8(0x37)
      Jump -50 ;; u8(0x99) i16(-50)
      GetURL2 send_vars=none ;; u8(0x9A) u8(0)
      GetURL2 send_vars=get ;; u8(0x9A) u8(1)
      GetURL2 send_vars=post ;; u8(0x9A) u8(2)
      If -50 ;; u8(0x9D) i16(-50)
      Call ;; u8(0x9E)
      GotoFrame2 play=false ;; u8(0x9F) u8(0)
      GotoFrame2 play=true ;; u8(0x9F) u8(1)

      ;; Nested instructions are performed first.
      ;; For example, this:
      (Multiply (Add (Push 5) (Push 10)) (Push 3))
      ;; ...is equivalent to:
      Push 5
      Push 10
      Add
      Push 3
      Multiply
    )
