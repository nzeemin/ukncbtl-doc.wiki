С версии 2022.3 (октябрь 2022) в эмуляторе реализовано звуковое устройство **Aberrant Sound Module** на базе AY-3-8912, по схеме от aberranthacker (Олег Цымбалюк).

Схема устройства [здесь](https://github.com/aberranthacker/aberrant_sound_module) и
также описана на [форуме](https://zx-pk.ru/threads/31953-aberrant-sound-module-dlya-uknts.html?p=1163732&viewfull=1#post1163732).

Устройство откликается по адресам 0177360, 0177362, 0177364, каждый из этих адресов это отдельный чип AY.
Запись слова -- выбираем регистр AY.
Запись слова -- пишем в регистр AY.
Устройство инвертирует сигналы, шина данных тоже инверсная, поэтому программно инверсию данных делать не нужно.

Устройство включается в эмуляторе командой **Emulator > AY Device on PPU**.

Фрагмент кода отправки блока регистров в AY, взят [отсюда](https://github.com/aberranthacker/akg_player/blob/332ccccef634755d710ab30a590d6beeb05ac2d7/akg_player.s#L1111):
```
        MOV  $0177360,R4
        MOV  $PSGReg01_Instr,R5

        CLR  R3
        MOV  R3,(R4)    # Register 0: Channel A Tone Period
        MOVB (R5)+,(R4) # Value: 8-bit fine tune A

        INC  R3
        MOV  R3,(R4)    # Register 1: Channel A Tone Period
        MOVB (R5)+,(R4) # Value: 4-bit coarse tune A

        INC  R3
        MOV  R3,(R4)    # Register 2: Channel B Tone Period
        MOVB (R5)+,(R4) # Value : 8-bit fine tune B

        INC  R3
        MOV  R3,(R4)    # Register 3: Channel B Tone Period
        MOVB (R5)+,(R4) # Value: 4-bit coarse tune B

        INC  R3
        MOV  R3,(R4)    # Register 4: Channel C Tone Period
        MOVB (R5)+,(R4) # Value : 8-bit fine tune C

        INC  R3
        MOV  R3,(R4)    # Register 5: Channel C Tone Period
        MOVB (R5)+,(R4) # Value: 4-bit coarse tune C
```