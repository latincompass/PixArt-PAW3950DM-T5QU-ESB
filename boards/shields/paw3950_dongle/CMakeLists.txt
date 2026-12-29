# PixArt PAW3950DM-T5QU - ESB round-display dongle shield sources
# GUI sources are copied unchanged from the proven BLE-GATT dongle.
# Copyright (c) 2026
# SPDX-License-Identifier: MIT

if(CONFIG_SHIELD_PAW3950_DONGLE)
    target_sources(app PRIVATE backlight_init.c)
    target_sources(app PRIVATE fault_recovery.c)
    target_sources(app PRIVATE mouse_dongle_screen.c)
    target_sources(app PRIVATE fendi_eyes.c)
endif()
