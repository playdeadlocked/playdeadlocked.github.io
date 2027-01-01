# Sound effect credits

Every sound in this folder is a recorded effect released under
**CC0 1.0 Universal (public domain dedication)**,
https://creativecommons.org/publicdomain/zero/1.0/ . No attribution is
legally required; it is given here anyway. No Mojang / Minecraft audio is
used, and none was used as a reference file: the samples were chosen by
measuring length, loudness and spectrum against the documented character of
each vanilla sound.

The license of each source page was checked on OpenGameArt (2026-11-07 and
2026-11-08): every page lists CC0 as its only license. The Kenney packs also
ship a CC0 license.txt.

## Processing

Each file was cut from its source (mono, 44.1 kHz), high-passed at 35 Hz,
trimmed of leading and trailing silence, given a short fade-in and a
fade-out, and loudness-matched per category: the gain brings the active RMS
(frames above -40 dB of the peak) to a category target (steps -17 dBFS,
digging -16, blocks -18, mobs and player voice -15, attacks -17, items -17,
explosions -13, cave ambience -22, rain -17), with at most 6 dB of peak
limiting and a -1 dBFS ceiling. Encoded as Ogg Vorbis (quality 3; quality 2
for ambience, weather and fire). Longer recordings were split into single
events; "from Ns" is the start time in the source file. The rain loop is the
source loop unchanged apart from gain. random/explode3 and explode4 layer a
short bang over the low rumble of a distant explosion (both CC0).

### Granular rebuilds (2026-11-08)

dig/stone, dig/gravel, dig/wood, dig/grass (all variants) and
player/fall_small, player/fall_big were rebuilt by a script: many 8-60 ms
Hann-windowed grains are cut from the loudest moments of the listed CC0
recordings, scheduled with an exponentially decaying density over 0.17-0.45 s
(one stronger leading grain), band-shaped per material and loudness-matched
as above. The goal was the dense, dry crumble of block digging instead of a
single click or a boomy knock; fall sounds are a low body thump plus a short
crunch layer. No Mojang audio was used or referenced.

### Synthesized voices (2026-11-11)

player/hurt1-4, mob/say1-10, mob/hurt1-5 and mob/death1-2 are original sounds
made from scratch by `tools/gen-voice-sounds.py` (no recordings used): a
glottal pulse source with pitch contour, jitter, shimmer and vocal fry, breath
and rasp noise, and a cascade of gliding formant resonators. They replace the
earlier CC0 recordings for those names. Run the script again to rebuild them.

The zombie set (mob/say, mob/hurt, mob/death) was remade on 2026-11-24 (1.8.3)
by the same script, still from scratch: instead of sung vowels it builds a
threatening throat (pitch that only falls, chaotic folds with subharmonics and
skipped pulses, an irregular false-fold rattle, loud rasp, a slack wide-band
throat, fluid bubbles, inhaled rattles and teeth hisses).

### Synthesized structure beds (2026-11-14, Part Z E-3)

ambient/site_generator1, site_drip1, site_groan1 and site_wind1 are original
seamless loops made from scratch by `tools/gen-structure-sounds.py` (no
recordings used or referenced): a running backup generator (50 Hz hum and
harmonics, a pulsed two-stroke chug, a rattling cowl), water dripping in a
closed concrete room with a short comb echo, distant organic groans (low
harmonic sweeps, low-passed for distance) with wet squelches, and wind through
broken windows (a gusting band with narrow whistling resonances and a loose
shutter knock). Played positionally at structures by src/core/audio/SiteBeds.js.

### Synthesized ambience beds (2026-11-14, Part Z B-4)

ambient/bed_wind1, bed_birds1, bed_insects1, bed_cave1 and bed_hum1 are
original seamless loops made from scratch by `tools/gen-ambience-sounds.py`
(no recordings used or referenced): wind is brown noise through a slowly
wandering band-pass with gusts and a faint whistle; birds are four made-up
songbird patterns (sine sweeps, trills, an FM warble) placed sparsely, near
and far; insects are three pulse-train chirpers on whole-cycle carriers plus a
soft trilling noise band; the cave bed is a low band-passed rumble with
resonant water drips and a small comb-filter echo; the infection hum is a
beating low drone with harmonics, a slow throb and a breathy band. Seeded,
loudness-matched to the ambience target (active RMS -22 dBFS, -1 dBFS
ceiling), Ogg Vorbis quality 2. Run the script again to rebuild them;
`--report out.json` prints the analysis numbers.

### More synthesized ambience beds (2026-11-17, Tier 3 T3-4)

ambient/bed_surf1, bed_desert1, bed_snow1, bed_swamp1, bed_leaves1, bed_owls1,
bed_rain_leaves1, bed_rain_roof1, bed_thunder1, bed_dino_day1 and
bed_dino_night1 are original seamless loops made from scratch by the same
script (`tools/gen-ambience-sounds.py --only <names>` rebuilds just these). No
recordings, mods or sound packs were used or referenced. Surf: swells of
band-passed noise with a rising wash, a soft-onset hiss and a low floor.
Desert: a dry band-pass wind with sparse high sand ticks. Snow: two thin
resonant moans drifting in pitch over a pale hiss. Swamp: made-up croaks
(pulsed low tones with harmonics), rising bubble blips and a murky drone.
Leaves: high band noise with a fast random flutter in gusts. Night birds:
sparse soft hoots (a low tone with breath), near and far. Rain on leaves:
bright hiss plus heavy decaying drips. Rain on a roof: random taps through a
resonant filter (dull drumming) over a low band. Thunder: three slow rolling
brown-noise rumbles with a short crackle and a faint far floor. Parasitic
Dino forest, day: humid air, a rasping buzzing band in long swells, a whirring
band, canopy drips and far deep calls (a gliding low formant tone, made up);
night: a low drone, two pulsing high chorus bands, low croaks and far deep
calls. Seeded, same loudness rules as above.

### Hell ambience (2026-11-27, 1.13.0)

ambient/hell_ash1, hell_soul1, hell_ember1, hell_blight1 and hell_basalt1 (one
seamless loop per Hell biome) and the mood one-shots hell_rumble1-2,
hell_wail1-2 and hell_crackle1-2 are original sounds made from scratch by
`tools/gen-hell-sounds.py` (oscillators and filtered noise only; no
recordings, mods or sound packs used or referenced). Ash Wastes: a low furnace
roar with a slow heave and dry crackle. Soul Valley: hollow cold wind and thin
tones that swell and fade. Ember Forest: a warm roar with dense crackle and
pops. Blight Forest: wet bubbling over a beating low drone. Basalt Spires: a
deep rumble, steam hiss bursts and grinding stone. Moods: a deep far rumble, a
bent far wail with a soft echo, a short burst of crackling. Seeded, the same
loudness rules as the beds above (moods -20 dBFS). block/hell_hiss1-2, the
steam hiss of water meeting Hell's heat, are made by the same script (bright
filtered noise that falls away, with a few spits; -16 dBFS).

### The Pyre Shepherd (1.15.0)

mob/hell_shepherd_toll1-2 (its lantern tolls: a cracked iron bell), hell_shepherd_roar1-2 (a deep hollow
roar), hell_shepherd_erupt1-2 (the floor bursting into flame) and hell_shepherd_stoke1 (a bellows breath
and a rising ember hiss) are original sounds made from scratch by `tools/gen-hellboss-sounds.py`
(oscillators and filtered noise only; no recordings, mods or sound packs used or referenced). Seeded.

### Afterglow weather and radio (1.22)

ambient/bed_ag_day1 (wind over ash with a dry hiss), bed_ag_night1 (a low wind with far creaking metal),
weather/ag_storm1 (the rad storm's roaring wind and rumble, a seamless loop), ag_dust1 (gritty dust storm
wind, a seamless loop), ag_zap1-2 (the storm's green lightning crackle), player/ag_cough1-3 (a dry cough)
and item/ag_radio_static1 (radio static, a seamless loop), ag_radio_tune1 (a dial squelch) are original
sounds made from scratch by `tools/gen-ag-sounds.py` (oscillators and filtered noise only; no recordings,
mods or sound packs used or referenced). Seeded.

### Ice Age weather and stove (1.24)

ambient/bed_ia_day1 (thin high air, snow sliding off a branch now and then), bed_ia_night1 (deep quiet with
far lake ice booming), weather/ia_wind1 (the wind rising before a blizzard, a seamless loop), ia_blizzard1
(the blizzard's roar and hissing snow, a seamless loop) and block/ia_stove1 (a burning iron stove, a seamless
loop) are original sounds made from scratch by `tools/gen-ia-sounds.py` (oscillators and filtered noise
only; no recordings, mods or sound packs used or referenced). Seeded.

ambient/bed_fm_day1 (wide wet air, the sea far out), bed_fm_night1 (low air and slow swell), weather/fm_surf1
(small waves at the edge), fm_rush1 (the tide coming in), fm_under1 (head under water), block/fm_lamp1 (a
lighthouse lamp burning) and block/fm_bell1 (the buoy bell) are original sounds made from scratch by
`tools/gen-fm-sounds.py` (oscillators and filtered noise only; no recordings, mods or sound packs used or
referenced). Seeded.

### Trick or Treat weather, corn and table (1.27)

The Trick or Treat beds (ambient/bed_tt_*), weather (weather/tt_*), the corn, bell, table, strike and dawn sounds
(block/tt_*) and the crow call (item/tt_call1..2) are original sounds made from scratch by `tools/gen-tt-sounds.py`
(oscillators and filtered noise only; no recordings, mods or sound packs used or referenced). Seeded.

### Deep in Debt sea, boat, phone and launch (26.1)

ambient/bed_dd_night1 (the open sea at night: slow swell, water slapping the hull close by, far wind, now and then a
low far-off knock or gulp, a seamless loop), weather/dd_lap1 (water lapping on the hull, a seamless loop),
block/dd_hull1-4 (the hull's timbers creaking), block/dd_rope1-3 (the anchor rope groaning), block/dd_phone_ring1 (an
old wall phone's hammered bell, two bursts), dd_phone_pick1 (the handset lifted), dd_phone_hang1 (the handset put
back), item/dd_line1 (an open telephone line's hiss and hum, a seamless loop), ambient/dd_launch_run1 and
dd_launch_idle1 (a slow inboard engine putting along and idling, seamless loops with a whole number of firings),
block/dd_crate1-2 (a wooden crate bumping the hull with a splash), player/dd_eye1 (a short wet sting) and
player/dd_ears1 (a dull blow and a muffled ring) are original sounds made from scratch by `tools/gen-dd-sounds.py`
(oscillators, filtered noise and simple resonators only; no recordings, mods or sound packs used or referenced).
Seeded. Loudness as above: the bed -24 dBFS active RMS, loops -18 to -24, one-shots -15 to -20, -1 dBFS ceiling.

The bait's view, the line and the thing in the water (26.3): ambient/dd_deep1 (under water: low pressure, far-off groans, a
few bubbles, a seamless loop), ambient/dd_groan1-3 (something enormous groaning far below), player/dd_plunge1-2 and
dd_surface1-2 (the head going under and coming up), player/dd_blink1-2 (a tiny wet click), player/dd_whisper1-4 (shaped
breath, no words), item/dd_take1-2 (a heavy thump on the line), item/dd_strain1-3 and dd_snap1-2 (the line creaking and
parting), block/dd_hull_hit1-3 and dd_hull_creak1-3 (a heavy blow on the hull, a long stressed creak), mob/dd_lunge1-2 (a
rush of water into a hit), mob/dd_flyby1-2 (something huge passing), mob/dd_wake1 (a fin cutting the water, a seamless loop)
and mob/dd_breach1 (the water bursting up, a breath, the crash) are original sounds made from scratch by the same tool
(`python3 tools/gen-dd-sounds.py --263`), the same way. Seeded. Loops -21 dBFS active RMS, one-shots -14 to -21.

### Cave-In mine, rock, lamp and canary (26.2)

ambient/bed_cv_deep1 (deep rock, a few drips, stones settling far off), ambient/bed_cv_wet1 (still black water and drips
in a flooded gallery) and ambient/bed_cv_draught1 (wind through cracks near the top) are seamless loops;
ambient/cv_settle1-3 (rock settling far off), block/cv_drip1-4 (one drop and its echo), block/cv_knock1-3 (one dull knock
inside the rock, the warning before a fall), block/cv_dust1-2 (dust trickling), block/cv_fall1-2 (the roof coming down),
block/cv_creak1-3 (a timber prop taking the weight), block/cv_fuse1 (a fuse), random/cv_blast1-2 (the blast rolling down
the tunnels), item/cv_lamp1 (the lamp's hiss, a seamless loop), item/cv_lamp_on1, cv_lamp_out1, cv_lamp_low1-3 (lit, going
out, sputtering), item/cv_oil1 (oil poured), block/cv_canary1-4, cv_canary_fret1-3 and cv_canary_quiet1 (chirps, a
restless flutter, falling silent), player/cv_breath1-3 (shallow breath in bad air) and ambient/cv_daylight1 (open air and
birds) are original sounds made from scratch by `tools/gen-cv-sounds.py` (oscillators, filtered noise and simple
resonators only; no recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -24 dBFS active
RMS, the lamp loop -26, one-shots -14 to -23, -1 dBFS ceiling.

### Silent Night village, sack, presents and carol (26.4)

Original sounds made from scratch by `tools/gen-sn-sounds.py` (oscillators, filtered noise and simple resonators only; no
recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -24 dBFS active RMS, loops -23 to -26,
one-shots -14 to -23, -1 dBFS ceiling.

ambient/bed_sn_snow1, bed_sn_wind1, bed_sn_blizzard1, bed_sn_firs1, bed_sn_hishouse1, bed_sn_cellar1 and bed_sn_burlap1
(snow by day, wind at night, the blizzard, his wood, his house, his cellar, inside the sack) are seamless loops, and so are
block/sn_fuse_hum1, block/sn_hearth1, block/sn_hearth_low1, item/sn_sparkler1, item/sn_musicbox1 and
ambient/sn_hum_low1, sn_hum_mid1, sn_hum_high1.
Bells and times of day: ambient/sn_bells1, sn_bell_toll1, sn_clock1, sn_dusk1, sn_morning1, sn_sleigh1-2, sn_belt_far1-3.
Lights and the fuse: block/sn_flicker1-4, sn_bulb_out1-3, sn_bulb_on1-2, sn_bulb_pop1-3, sn_bulb_mend1, sn_fuse_trip1-2,
sn_fuse_set1. The fire and the chimney: block/sn_hearth_lit1, sn_hearth_out1, sn_soot1-2, sn_boots_chimney1. Doors and hiding:
block/sn_rattle1-3, sn_bolt1-2, sn_bolt_break1, sn_door_locked1, sn_unlock1, sn_wardrobe_in1, sn_wardrobe_out1,
sn_window_knock1-3. Him and the sack: player/sn_belt1-4, sn_belt_hold1, sn_boots_snow1-4, sn_grab1, sn_sack_breath1-3,
sn_sack_hit1-4, sn_sack_cut1-3, sn_sack_open1, sn_sack_lift1, sn_wake1, block/sn_full_sack1-3, sn_cut_down1. Presents and small
things: item/sn_shake_rattle1-2, sn_shake_soft1-2, sn_shake_tick1, sn_shake_none1, sn_shake_scratch1, sn_unwrap1-2, sn_laugh1,
sn_calendar1, sn_musicbox_break1, sn_sparkler_on1, sn_cracker1-2, sn_flare1, sn_handbell1-2, sn_globe1, sn_scissors1-2,
sn_coin_key1. Copies and wood: ambient/sn_hum_cut1, sn_copy_step1-3, sn_copy_door1, sn_copy_bell1, sn_copy_call1-2,
block/sn_nut_wind1, sn_nut_step1-4, sn_nut_stop1.

The tune of item/sn_musicbox1 and of the three hums is "Silent Night" (Franz Xaver Gruber, 1818), which is in the public
domain. It is written out as notes in the script and played by the script's own oscillators; no recording or printed
arrangement was used, and nobody sings: the voices are synthesized.

### Get Well Soon hospital, band and staff (26.5)

Original sounds made from scratch by `tools/gen-gw-sounds.py` (oscillators, filtered noise and simple resonators only; no
recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -24 dBFS active RMS (the ward -26, the
strip lights -27), loops -20 to -25, one-shots -14 to -25, -1 dBFS ceiling. The four beeps of the band are set by peak instead
(-19, -11, -6 and -2.8 dBFS): how loud they are is what they mean.

ambient/bed_gw_ward1, bed_gw_lights1, bed_gw_basement1, bed_gw_theatre1, bed_gw_rain1, bed_gw_yard1 and bed_gw_duct1 (night
ward, strip lights, basement, theatre, rain on the windows, the yard, the ducts) are seamless loops, and so are ambient/gw_radio1,
block/gw_trolley1, gw_trolley_fast1, gw_gas_hiss1, gw_wheelchair1, gw_shutter1, gw_lift1, gw_van1, player/gw_ride1 and gw_charge1.
The band and the heart: player/gw_beep_calm1, gw_beep_up1, gw_beep_loud1, gw_beep_race1, gw_beep_far1, gw_beep_muffled1,
gw_heart1-2, gw_heart_hard1-2, gw_flat1, gw_band_read1, gw_band_no1, gw_band_wrap1, gw_band_cut1. The night: ambient/gw_thunder1-3,
gw_count_bell1, gw_chime1, gw_speaker1-4, gw_speaker_kind1, gw_six1, gw_dawn1, gw_hum1-2, gw_hum_far1, gw_phone1, gw_phone_up1,
gw_phone_breath1, gw_card1. The staff: block/gw_tray_near1-4, gw_tray_far1-3, gw_trolley_bump1, gw_gas_valve1, gw_gas_end1,
player/gw_step_soft1-4, gw_step_heel1-4, gw_step_heavy1-4, gw_step_bare1-4, gw_glove1-3, gw_stamp1-2, gw_hit_wall1-2, gw_needle1,
gw_wrist1. Theatre 3: player/gw_ride_light1-2, gw_strap_on1, gw_strap_pull1-3, gw_strap_off1, gw_lamp_on1, gw_lamp_turn1,
gw_tool1-4, gw_mask_down1, gw_mask_breath1, gw_sleep1, gw_wake1, gw_crawl1-4. Doors and machines: block/gw_door1-2, gw_door_flap1,
gw_door_lock1, gw_door_unlock1, gw_door_locked1-2, gw_buzzer1, gw_buzzer_long1, gw_magnet_on1, gw_magnet_off1, gw_shutter_end1,
gw_crank1-3, gw_power_off1, gw_power_on1, gw_switch1-2, gw_strip_on1-2, gw_strip_flicker1-3, gw_strip_out1-3, gw_lift_ding1,
gw_lift_door1, gw_grille1, gw_locker_in1, gw_locker_out1, gw_curtain1-2, gw_blanket1-2, gw_bed1-2, gw_drawer1, gw_chute1, gw_grate1,
gw_safe1, gw_clock1-2, gw_hands1, gw_van_start1, gw_van_door1. Things: item/gw_torch_click1-2, gw_papers1-2, gw_stamp1,
gw_bottle_break1-2, gw_bell1-2, gw_extinguisher1-2, gw_shears1, gw_syringe1, gw_pills1, gw_icebox1, gw_keys1, gw_hairpin1, gw_suture1.

The Surgeon's three notes (ambient/gw_hum*), the waltz on the wireless (ambient/gw_radio1), the notes of ambient/gw_card1 and what
Old Bill sings are our own, written as notes in the scripts. Nobody says a word: the voices are synthesized.

### Mind the Gap train, stations and passengers (26.6)

Original sounds made from scratch by `tools/gen-mg-sounds.py` (oscillators, filtered noise and simple resonators only; no
recordings, mods or sound packs used or referenced; no real railway's chime, voice or announcement was used or copied).
Seeded. Loudness as above: beds -24 dBFS active RMS (the quiet ones -25 to -28), loops -18 to -30, one-shots -14 to -26, -1
dBFS ceiling.

Seamless loops: ambient/ mg_run_slow1, mg_run_mid1, mg_run_fast1, mg_run_open1, mg_busker1, bed_mg_cars1, bed_mg_halt1,
bed_mg_flooded1, bed_mg_clocks1, bed_mg_clocks_on1, bed_mg_home1, bed_mg_lost1, bed_mg_works1, bed_mg_field1, bed_mg_crowd1,
bed_mg_garden1, bed_mg_school1, bed_mg_depot1, bed_mg_yours1, bed_mg_tunnel1; block/ mg_door_alarm1, mg_lamp_burn1,
mg_scrape1, mg_urn1, mg_stove1, mg_fry1; player/ mg_bin1, mg_walker_run1, mg_crowd_walk1; item/ mg_flare_burn1.

The rest: ambient/ mg_pass1, mg_rush1, mg_chime1, mg_chime_warn1, mg_chime_last1, mg_announce_low1, mg_busker_end1,
mg_announce_name1, mg_home1, mg_endline1, mg_signal_halt1, mg_announce1-6, mg_birds1-3; block/ mg_clack1-4, mg_clack_far1-3,
mg_jolt1-2, mg_air1-2, mg_creak1-4, mg_rattle1-3, mg_points1, mg_brake_end1, mg_door_shut1, mg_board_break1, mg_tear1,
mg_brake1, mg_door_open1, mg_emergency1, mg_coupling1, mg_signal_arm1, mg_pry1, mg_cut1, mg_strike1, mg_weight_slip1,
mg_signal_bell1, mg_door_hold1-2, mg_lamp_fill1, mg_lamp_on1, mg_lamp_off1, mg_urn_boil1, mg_clocks_start1, mg_station_clock1,
mg_window_hand1, mg_lamp_sputter1-3, mg_lamp_swing1-2, mg_lamp_out1-3, mg_bolt1, mg_unbolt1, mg_gang_open1, mg_gang_shut1,
mg_unlock1, mg_board_off1, mg_lever1, mg_fuse1, mg_locker_in1, mg_locker_out1, mg_bunk1, mg_handle_fit1, mg_handle_down1,
mg_handle_up1, mg_machine1, mg_locked1-2, mg_board1-2, mg_board_hit1-2, mg_scrape_hit1-3, mg_curtain1-2, mg_seat1-2,
mg_window_knock1-3, mg_tick1-2; player/ mg_insp_step1-4, mg_insp_step_far1-3, mg_insp_click1-4, mg_insp_click_far1-2,
mg_insp_lamp1, mg_collar1, mg_bin_lid1, mg_unfold1, mg_shove1, mg_bag_latch1, mg_swim_near1, mg_tag1, mg_walker_drop1,
mg_pull_under1, mg_driver_knock1, mg_ride_out1, mg_crowd_turn1, mg_broom1-4, mg_bin_drop1-2, mg_walker_feel1-4,
mg_walker_step1-4, mg_fold1-3, mg_bag_snap1-3, mg_bag_hop1-3, mg_swim1-3, mg_wade1-4, mg_shuffle1-4, mg_driver_step1-4,
mg_hand_rim1-3; item/ mg_ticket1-2, mg_punch1-2, mg_ticket_bad1, mg_coin1, mg_slide1, mg_oil1, mg_flare_end1, mg_bag_full1,
mg_hand_lamp1, mg_book1, mg_keys1, mg_flare1, mg_glass1, mg_handbell1-2, mg_umbrella1-2.

The four notes of the chime (ambient/mg_chime*) and the busker's waltz (ambient/mg_busker1, mg_busker_end1) are our own,
written as notes in the script. The speaker (ambient/mg_announce*) and the voices (mob/mindthegap/) say no word of any
language: they are synthesized.

### Closing Time shopping centre, dummies and night staff (26.7)

Original sounds made from scratch by `tools/gen-ct-sounds.py` (oscillators, filtered noise and simple resonators only; no
recordings, mods or sound packs used or referenced; no real shop's music, chime or announcement was used or copied).
Seeded. Loudness as above: beds -24 to -30 dBFS active RMS, loops -17 to -29, one-shots -14 to -26, -1 dBFS ceiling.

Seamless loops: ambient/ bed_ct_lower1, bed_ct_lower_on1, bed_ct_ground1, bed_ct_ground_on1, bed_ct_first1,
bed_ct_first_on1, bed_ct_second1, bed_ct_second_on1, bed_ct_carpark1, bed_ct_pictures1, bed_ct_roof1, bed_ct_ceiling1,
ct_film1, ct_arcade1, ct_shopmusic1, ct_lorry1; block/ ct_shutter_run1, ct_big_run1, ct_gen_run1, ct_cable1, ct_neon1,
ct_escalator1, ct_lift1, ct_vend_hum1, ct_projector1, ct_fountain1, ct_fry1; player/ ct_head_roll1, ct_dresser_trolley1,
ct_polisher1, ct_polisher_beep1, ct_windup_walk1, ct_windup_drum1; item/ ct_alarm1, ct_trolley1.

The rest: ambient/ ct_chime1, ct_closing1, ct_closing_slow1, ct_feedback1, ct_bell1, ct_heating1, ct_murmur1-5,
ct_pigeons1-2, ct_lorry_in1, ct_lorry_out1, ct_end_front1, ct_end_sold1, ct_end_down1, ct_end_display1, ct_scare_heads1,
ct_scare_coat1, ct_scare_hand1, ct_near1; block/ ct_shutter_start1, ct_shutter_end1, ct_big_start1, ct_big_end1, ct_trip1,
ct_glass_break1, ct_shutter_unlock1, ct_front_doors1, ct_gen_start1, ct_gen_stop1, ct_floor_off1, ct_baler1,
ct_winch_slip1, ct_vend1, ct_booth1, ct_phone_ring1, ct_lift_bell1, ct_till_open1, ct_escalator_start1,
ct_escalator_stop1, ct_shutter_crank1-3, ct_shutter_rattle1-2, ct_fuel1, ct_fuse1, ct_plug1, ct_wedge1, ct_till1,
ct_gate1, ct_projector_end1, ct_rewind1, ct_unlock1, ct_kettle1, ct_key_good1, ct_key_bad1, ct_phone_line1,
ct_gen_pull1-3, ct_breaker1-2, ct_row1-4, ct_flicker1-3, ct_key1-4, ct_lever1-2, ct_neon_flick1-3, ct_lift_door1-2,
ct_winch1-3, ct_desk1-2, ct_door1-2, ct_door_shut1-2, ct_locked1-2, ct_rail1-2, ct_curtain1-2, ct_wardrobe1-2, ct_box1-2;
player/ ct_clack_tile1-6, ct_clack_carpet1-6, ct_clack_metal1-6, ct_squeak1-4, ct_creak1-6, ct_knock1-4, ct_apart1-3,
ct_creep1-4, ct_join1-3, ct_head_off1, ct_head_set1-2, ct_step_plastic1-6, ct_card_slide1-4, ct_card_flap1-3,
ct_card_hug1, ct_card_wilt1, ct_balls_grab1, ct_balls_sink1, ct_loader_put1, ct_glass_crack1, ct_dresser_step1-4,
ct_tape_out1-2, ct_tape_in1-2, ct_pins1-3, ct_snip1-2, ct_dresser_set1-2, ct_caught1, ct_change1, ct_free1,
ct_polisher_start1, ct_polisher_stop1, ct_tile_shut1, ct_arm_down1, ct_arm_up1, ct_loader_lift1, ct_audience_turn1,
ct_audience_seats1, ct_polisher_bump1-2, ct_tile_slide1-2, ct_crawl1-4, ct_arm_take1-2, ct_windup_wind1-3,
ct_windup_down1, ct_windup_fall1, ct_loader_list1, ct_balls1-4, ct_balls_under1-2, ct_loader_step1-4, ct_glass_knock1-3;
item/ ct_camera1, ct_film_load1, ct_battery1, ct_glowstick1, ct_spot1, ct_trainers1, ct_trolley_grab1, ct_cradle_handle1,
ct_solvent1, ct_tea1, ct_coin1, ct_label1, ct_photo_fade1, ct_photo_gone1, ct_mirror1, ct_torch1, ct_phone_light1,
ct_mask1, ct_coat1, ct_alarm_set1, ct_plan1, ct_receipt1, ct_keys1, ct_plaster1, ct_flash1, ct_bat1-2, ct_bar1-2,
ct_pan1-2, ct_scissors1-2, ct_trolley_bump1-2.

The tannoy's three notes (ambient/ct_chime1), the shop music (ambient/ct_shopmusic1), the waltz of the film
(ambient/ct_film1), the tunes of the arcade (ambient/ct_arcade1), what the bear drums (player/ct_windup_drum1) and what
the Window Dresser hums are our own, written as notes in the scripts. The tannoy (ambient/ct_murmur*, ct_closing*) and the
voices (mob/closingtime/) say no word of any language: the words are in the subtitles.

### Out of Your Depth sonar, boat, sea bed and wire (26.9)

Original sounds made from scratch by `tools/gen-od-sounds.py` (oscillators, filtered noise and simple resonators only; no
recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -24 to -29 dBFS active RMS, loops -17
to -29, one-shots -13 to -26, -1 dBFS ceiling. Checked by numbers and spectra only, not by ear.

Seamless loops: ambient/ bed_od_cabin1, bed_od_dry1, bed_od_flooded1, bed_od_halfway1, bed_od_hollow1, bed_od_shelf1,
bed_od_station1,
bed_od_surface1, bed_od_wall1, od_dorothy1, od_wire1; block/ od_bell_air1, od_blow1, od_charge1, od_crank1, od_dockpump1,
od_flood1, od_horn1, od_kettle1, od_leak1, od_motor_back1, od_motor_full1, od_motor_half1,
od_motor_quiet1, od_pump1, od_reels1, od_scrape1, od_tick1, od_winch1; player/ od_breath_short1, od_floor_breath1,
od_heart1, od_lamp_gape1, od_lamp_hum1, od_long_slide1; item/ od_clicker1, od_flare1.

The rest: ambient/ od_answer1-6, od_answer_wet1-2, od_bow1-6, od_buoy1-2, od_end_hands1, od_end_left1, od_end_light1,
od_end_report1, od_end_soon1, od_end_too1, od_far1-6, od_musicbox1, od_musicbox_slow1, od_near1, od_ownvoice1,
od_scare_hand1, od_scare_photo1, od_scare_second1, od_scare_suit1, od_scare_under1, od_topside1-6, od_wire_crackle1-4,
od_wire_dead1, od_wire_off1, od_wire_on1; block/ od_airin1, od_battery_low1, od_box1-2, od_bump1-3, od_bunk1,
od_cast1, od_charged1, od_chart1-2, od_crate1, od_creak_large1-4, od_creak_small1-6, od_crushed1, od_discharge1,
od_dock1, od_dockpump_start1, od_door1-2, od_door_shut1-2, od_drip1-3, od_echo_copy1-2, od_echo_far1-3,
od_echo_near1-3, od_echo_soft1-2, od_fuse1, od_groan1-3, od_hammer1-4, od_hatch1, od_hatch_shut1, od_horn_off1,
od_kettle_boil1, od_kettle_ring1, od_knock1-4, od_knock_far1-3, od_knock_locker1, od_knock_out1-6, od_ladder1-3,
od_lamp_off1, od_lamp_on1, od_leak_open1-2, od_lever1-2, od_lock_drain1, od_lock_flood1, od_lockdoor1,
od_lockdoor_shut1, od_locked1-2, od_locker1-2, od_lure_blink1-2, od_moor1, od_motor_start1, od_motor_stop1,
od_notch1-2, od_patch1, od_ping1, od_ping_heard1, od_plate_bolt1, od_post_blink1-2, od_power1, od_power_off1,
od_pump_start1, od_pump_stop1, od_reels_stop1, od_rivet1-3, od_rudder1-3, od_scrap1, od_seat1, od_slosh1-3,
od_splash1, od_surface1, od_switch1-3, od_switch_big1, od_tap1-2, od_tape_take1, od_tug1-2, od_valve1-2, od_wedge_in1,
od_winch_stop1, od_wire_clip1, od_wire_cut1; player/ od_breath_burst1-2, od_breath_hold1, od_breath_in1-4,
od_breath_out1-4, od_bubbles1-5, od_bubbles_big1, od_crab1-3, od_down1, od_eye_open1, od_eye_shut1, od_floor_groan1,
od_floor_rise1, od_floor_shift1, od_floor_stir1-3, od_gulper_bump1-2, od_hose_torn1, od_jelly1-2, od_knocker_crawl1-4,
od_knocker_land1-2, od_knocker_off1-2, od_knocker_pry1-3, od_knocker_stroke1-2, od_lamp_close1, od_lamp_open1,
od_lamp_recoil1, od_lamp_snap1, od_lift1, od_long_coil1, od_long_go1, od_long_near1-2, od_long_pass1-3,
od_long_squeeze1-3, od_step_bed1-6, od_step_metal1-6, od_step_ooze1-4, od_suit_creak1-4, od_suit_curl1, od_suit_fall1,
od_suit_feel1-2, od_suit_grab1, od_suit_off1, od_suit_on1, od_suit_skitter1-3, od_suit_step1-6, od_suit_turn1-3,
od_swim1-3, od_wake1; item/ od_battery1, od_bottle1, od_card1, od_clicker_down1, od_clicker_wind1-2, od_crowbar1-2,
od_flare_light1, od_flare_out1, od_handlamp1, od_key1, od_note1, od_plate1, od_scraps1, od_tank1, od_tape1, od_tin1,
od_unlock1, od_vent1, od_wedge1.

The three tones of the listening post (block/od_horn1), the music box (ambient/od_musicbox1, od_musicbox_slow1) and the
two notes at the end of Topside's lines are our own, written as notes in the script. The wire (ambient/od_topside*,
od_answer*) and the voices (mob/outofyourdepth/) say no word of any language: the words are in the subtitles.

### Last Period bell, school, staff and PA

Original sounds made from scratch by `tools/gen-lp-sounds.py` (oscillators, filtered noise and simple resonators only;
no recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -25 to -30 dBFS active RMS,
loops -14 to -29, one-shots -12 to -26, -1 dBFS ceiling. Checked by numbers and spectra only, not by ear.

Seamless loops: ambient/ bed_lp_arts1, bed_lp_basement1, bed_lp_classes1, bed_lp_detention1, bed_lp_dining1,
bed_lp_gym1, bed_lp_halls1, bed_lp_library1, bed_lp_roof1, bed_lp_science1, bed_lp_vent1, bed_lp_yard1, lp_band1,
lp_farewell1, lp_rain_glass1, lp_rain_roof1, lp_rain_yard1; block/ lp_boiler1, lp_burner1, lp_bus1, lp_bus_ride1,
lp_chalk_line1, lp_fan1, lp_last_bell1, lp_laundry1, lp_shower1, lp_simmer1, lp_tube_hum1, lp_vend_hum1; player/
lp_bucket1, lp_cloud1, lp_dunn_near1, lp_hum1-3, lp_hush1, lp_ladle_drag1, lp_rope_down1, lp_trolley1; item/
lp_airhorn1.

The rest: ambient/ lp_chime1, lp_end_bus1, lp_end_front1, lp_end_held1, lp_end_roof1, lp_last_period1, lp_murmur1-6,
lp_murmur_short1-3, lp_pa_note1-8, lp_pa_off1, lp_scare_chair1, lp_scare_face1, lp_scare_locker1, lp_scare_near1,
lp_scare_note1, lp_thunder1-3; block/ lp_ash1-2, lp_bell1, lp_bell_short1, lp_boiler_door1, lp_boiler_out1, lp_bolt1,
lp_book_in1-3, lp_bounds1, lp_burner_off1, lp_burner_on1, lp_bus_clip1, lp_bus_door1-2, lp_bus_in1, lp_bus_out1,
lp_buzz1, lp_cage1-2, lp_cage_burst1, lp_chair1-3, lp_chalk1-4, lp_climb1-4, lp_clock1-2, lp_clock_jump1, lp_coin1,
lp_coldstore1-2, lp_cupboard1-2, lp_curtain1-2, lp_desk1-2, lp_door1-3, lp_door_shut1-3, lp_double1-2,
lp_double_shut1-2, lp_drawer1-2, lp_drip1-3, lp_fan_off1, lp_fan_on1, lp_front_doors1, lp_glass_break1, lp_hatch1-2,
lp_jar1-2, lp_ladder1-2, lp_last_bell_end1, lp_last_bell_tied1, lp_lights_out1, lp_locked1-2, lp_locker1-3,
lp_locker_rattle1-2, lp_locker_shut1-3, lp_mix_bad1, lp_mix_good1, lp_page1-2, lp_piano1-8, lp_piano_dead1-2,
lp_piano_key1, lp_piano_lid1, lp_piano_right1, lp_piano_wrong1-3, lp_pipe1-5, lp_pipes1, lp_plate1-2, lp_plate_break1,
lp_pour1-3, lp_rope_falls1, lp_rope_pull1-2, lp_scrape1, lp_shower_off1, lp_shower_on1, lp_signed1, lp_sink1,
lp_stage1-2, lp_stamp1-2, lp_stamp_date1, lp_switch1-2, lp_toilet1, lp_tray1-2, lp_tubes_off1, lp_tubes_on1-3,
lp_unlock1-2, lp_unsigned1, lp_valve1-3, lp_vend1, lp_vent1-2, lp_vent_crawl1-4, lp_wade1-3, lp_window1,
lp_wipe_board1; player/ lp_board1-4, lp_bottle_break1-3, lp_bucket_squeak1-4, lp_caught1, lp_coach_chairs1-2,
lp_coach_door1-2, lp_coach_run1-6, lp_coach_scrape1-2, lp_coach_sit1, lp_coach_step1-6, lp_coach_wall1-3,
lp_dunn_door1-2, lp_dunn_step1-6, lp_dunn_take1, lp_fairlie_rush1-4, lp_fairlie_turn1-2, lp_free1, lp_glass_step1-2,
lp_grice_keys1-6, lp_grice_step1-6, lp_hum_slow1-3, lp_hush_in1, lp_hush_out1, lp_keys_taken1, lp_keys_try1-3,
lp_keys_turn1, lp_ladle1-3, lp_lunch_step1-6, lp_metronome1-2, lp_mop1-4, lp_mop_wring1-2, lp_paper_burn1,
lp_paper_crumple1-2, lp_paper_point1-3, lp_paper_rustle1-6, lp_paper_stand1, lp_paper_wet1, lp_quill_fingers1-3,
lp_quill_open1, lp_quill_step1-4, lp_rope_swing1-2, lp_step_carpet1-6, lp_step_sock1-4, lp_step_terrazzo1-6,
lp_step_wet1-4, lp_step_wood1-6, lp_sub_coat1, lp_sub_step1-6, lp_taken1, lp_trolley_squeak1-4, lp_voss_bottles1-6,
lp_voss_step1-6, lp_voss_throw1-2, lp_wake1, lp_whistle1-2, lp_wipe1-2; item/ lp_ball1-4, lp_ball_throw1, lp_bat1-2,
lp_battery1, lp_card1, lp_card_drop1, lp_extinguisher1-2, lp_first_aid1, lp_glowstick1, lp_ivory1, lp_key1, lp_milk1,
lp_paper1-2, lp_pass1, lp_phone1, lp_phone_buzz1, lp_plaster1, lp_plate_pick1, lp_rope1, lp_scissors1-2, lp_skiprope1,
lp_slop1-2, lp_soap1, lp_soda1, lp_tie1, lp_torch1.

The tune Miss Fairlie hums (player/lp_hum1-3, lp_hum_slow1-3), the PA chime (ambient/lp_chime1), the march of the
school band (ambient/lp_band1) and the four endings are our own, written as notes in the script. The PA
(ambient/lp_murmur*) and the voices (mob/lastperiod/) say no word of any language: the words are in the subtitles.

### SCP: Breakout creatures, prison, city, radio and helicopter

Original sounds made from scratch by `tools/gen-br-sounds.py` (oscillators, filtered noise and simple resonators only;
no recordings, mods or sound packs used or referenced). Seeded. Loudness as above: beds -23 to -30 dBFS active RMS,
loops -14 to -31, one-shots -13 to -26, -1 dBFS ceiling. Checked by numbers and spectra only, not by ear.

LICENCE: these files, and the voices `mob/breakout/*.ogg`, are made after articles of the SCP Foundation wiki and are
under CC BY-SA 3.0 (src/modes/breakout/LICENSE.md), unlike the rest of the game. They are made after the words of the
articles alone, not after any game or film. Do not use them in another mode.

Seamless loops: ambient/ bed_br_burnt1, bed_br_dawn1, bed_br_day1, bed_br_edge1, bed_br_floors1, bed_br_heavy1, bed_br_house1,
bed_br_leaves1, bed_br_light1, bed_br_machine1, bed_br_night1, bed_br_oldtown1, bed_br_park1, bed_br_pocket1,
bed_br_rain1, bed_br_rain_in1, bed_br_roof1, bed_br_tunnel1, bed_br_yard1, br_heli1, br_heli_far1, br_heli_inside1,
br_heli_pad1, br_radio_static1; block/ br_079_hum1, br_079_tape1, br_294_hum1, br_914_key1, br_914_run1, br_acid1,
br_alarm1, br_alarm_far1, br_crank1, br_crate_chute1, br_crate_smoke1, br_flood1, br_floodlight_hum1, br_generator1,
br_lift1, br_red_lamp1, br_tubes1; player/ br_049_hum1, br_049_work1, br_096_cry1, br_096_rush1, br_096_scream1,
br_1048_dance1, br_1048a_ears1, br_1048a_shriek1, br_106_near1, br_131_wheel1, br_173_drag1, br_457_big1, br_457_man1,
br_457_small1, br_682_drag1, br_939_gas1, br_966_sleepless1, br_999_purr1, br_999_slide1, br_cola_heart1,
br_dementia1, br_eyes_shut1, br_fever1, br_hunted1; item/ br_extinguisher1, br_goggles1, br_torch1.

The rest: ambient/ br_939_call1-8, br_939_name1-2, br_bird1-6, br_birds_up1-2, br_creak1-3, br_crow1-2, br_day1, br_dusk1,
br_end_flight1, br_end_lost1, br_file1, br_glassfall1-2, br_gust1-3, br_heli_away1, br_heli_door1, br_heli_gun1-3,
br_heli_land1, br_heli_over1, br_last_dawn1, br_met1, br_near1, br_owl1-2, br_pigeon1-2, br_pocket_door1-2,
br_pocket_in1, br_pocket_laugh1-2, br_pocket_out1, br_pocket_step1-3, br_pocket_wrong1, br_radio_lost1, br_radio_off1,
br_radio_on1, br_radio_pilot1-4, br_radio_short1-3, br_radio_tone1, br_radio_tune1-2, br_radio_voice1-8,
br_thunder1-3, br_wall_shot1-3, br_wall_warn1-2, br_wind_in1; block/ br_079_beep1-3, br_079_keys1-4, br_079_no1,
br_079_off1, br_079_on1, br_079_plug1, br_079_type1-3, br_294_coin1, br_294_cup1, br_294_keys1-4, br_294_no1,
br_294_pour1, br_914_booth1-2, br_914_dial1-2, br_914_fine1, br_914_rough1, br_914_stop1, br_board1-3,
br_board_break1-2, br_board_hit1-3, br_board_off1-2, br_box1-2, br_breaker1-3, br_cabinet1-2, br_cans1-2, br_car1-2,
br_cell1-2, br_cell_shut1-2, br_crank_end1, br_crate_land1, br_crate_open1, br_door1-2, br_door_bang1-3,
br_door_locked1-2, br_door_no1, br_door_shut1-2, br_door_yes1, br_doors_all1, br_drawer1-2, br_drip1-4, br_fence1-2,
br_floodlight1, br_fuel1, br_gate1-2, br_generator_off1, br_generator_start1, br_heavy1, br_heavy_shut1, br_ivy1-3,
br_lift_call1, br_lift_doors1-2, br_lift_stop1, br_locker1-2, br_pipe1-3, br_power_off1, br_power_on1, br_radio_set1,
br_roof_door1, br_safe1, br_safe_dial1-2, br_shelf1-2, br_shutter1-2, br_till1, br_tube_flicker1-3, br_tubes_off1,
br_tubes_on1, br_vent1-2, br_wade1-4, br_window1-2; player/ br_049_robe1-3, br_049_step1-6, br_049_touch1,
br_096_run1-6, br_096_seen1, br_096_sit1, br_096_take1, br_096_wall1-2, br_1048_build1, br_1048_draw1-2, br_1048_hug1,
br_1048_step1-4, br_1048c_cut1-2, br_1048c_step1-4, br_106_climb1-3, br_106_corrode1-3, br_106_light1, br_106_sink1,
br_106_step1-6, br_106_take1, br_106_wall1-2, br_131_stop1-2, br_173_door1-3, br_173_scrape1-6, br_173_snap1-2,
br_173_stop1-3, br_173_turn1-2, br_457_grow1, br_457_out1, br_457_shriek1-2, br_457_split1, br_457_step1-4,
br_457_write1-2, br_682_adapt1, br_682_claw1-3, br_682_far1-3, br_682_rise1, br_682_run1-4, br_682_step1-6,
br_682_wall1-2, br_939_bite1-2, br_939_click1-3, br_939_forget1, br_939_remember1, br_939_run1-4, br_939_step1-6,
br_966_bones1-2, br_966_step1-4, br_966_wave1, br_999_joy1, br_999_jump1-2, br_blink1-2, br_breath1-3, br_corroded1-2,
br_cough1-3, br_cured1, br_death1, br_eyes_dry1, br_gone1, br_happy1, br_heart1-2, br_infected1, br_shiver1-3,
br_sick_bite1-2, br_sick_crawl1-4, br_sick_door1-3, br_sick_fall1-2, br_sick_grab1-2, br_sick_rise1-2,
br_sick_step1-6, br_tired1-2, br_unreal1-6, br_wake1; item/ br_bag_off1, br_bag_on1, br_bag_throw1, br_bandage1,
br_battery1, br_black1, br_bucket1, br_cable1, br_card1, br_cola1, br_crowbar1-2, br_cup1, br_extinguisher_end1,
br_file1-2, br_flash1, br_flash_charge1, br_flash_empty1, br_flashlight1, br_fuel_can1, br_goggles_off1,
br_goggles_on1, br_key1, br_lavender1-2, br_lead1, br_light_set1, br_nails1, br_page1-2, br_parts1, br_photo1,
br_pill1, br_pill_can1, br_radio1, br_refill1, br_ring_off1, br_ring_on1, br_splint1, br_sweets1-2, br_tin1,
br_torch_on1, br_torch_out1, br_vest1.

The tune SCP-049 hums (player/br_049_hum1), the six bird songs, the radio's three tones and the ending
(ambient/br_end_flight1) are our own. The voices (ambient/br_radio_*, br_wall_warn*, br_939_*) are synthesized and say
no words of any language: the subtitles have the words.

### Heatwave desert, water, what lives in the sand, storm and rain (26.13)

tools/gen-hw-sounds.py (347 files, seeded): oscillators, noise and simple resonators, no recordings and no samples. The two
tunes (ambient/hw_dawn1, hw_dusk1, and hw_rain_song1) are our own. What each is for: tools/creature-sounds/heatwave-sounds.md.

Seamless loops: ambient/ bed_hw_after1, bed_hw_calm1, bed_hw_cave1, bed_hw_evening1, bed_hw_night1, bed_hw_noon1,
bed_hw_pipe1, bed_hw_rain1, bed_hw_rain_in1, bed_hw_rain_roof1, bed_hw_storm1, bed_hw_storm_far1, bed_hw_storm_in1,
hw_frogs1, hw_lake1, hw_river1, hw_sand_hiss1; block/ hw_boil1, hw_fuse1, hw_knocker1, hw_radio1, hw_sand_run1,
hw_still1, hw_wind_wheel1; player/ hw_dried_drink1, hw_dried_stand1, hw_ear1, hw_ear_digger1, hw_ear_long1,
hw_ear_steps1, hw_furrow1, hw_furrow_far1, hw_long_body1, hw_long_dune1, hw_long_hum1, hw_needle1, hw_slide1,
hw_thirst_bad1, hw_waver_slide1; item/ hw_flare_burn1, hw_lamp_hum1.

The rest: ambient/ hw_bloom1-3, hw_dawn1, hw_drop_sand1-4, hw_dusk1, hw_first_drops1, hw_frog1-3, hw_gust1-3,
hw_new_spell1, hw_rain_comes1, hw_rain_song1, hw_scare_hares1, hw_scare_horn1, hw_scare_prints1, hw_scare_seat1,
hw_storm_gust1-3, hw_storm_hits1, hw_storm_over1, hw_storm_warn1, hw_thunder1-3, hw_thunder_far1-3; block/
hw_barometer_fair1, hw_barometer_falling1, hw_barometer_storm1, hw_barometer_tap1-2, hw_board1-3, hw_box1-2,
hw_bus_creak1-4, hw_bus_dead1, hw_bus_door1-2, hw_bus_horn1, hw_church_bell1-2, hw_cloud1, hw_cupboard1-2, hw_dew1,
hw_dew_set1, hw_drip1-4, hw_fuse_light1, hw_knocker_stop1, hw_knocker_wind1-2, hw_loose_door1-2, hw_pipe_groan1-3,
hw_pour1-3, hw_pump1-4, hw_pump_dry1-3, hw_pump_first1, hw_radio_tune1-2, hw_rocket_burst1-3, hw_rocket_climb1,
hw_rocket_go1-3, hw_rocket_set1, hw_sand_cave1-2, hw_sand_fall1-4, hw_seep1, hw_sign1-3, hw_still_full1,
hw_still_set1, hw_well_down1, hw_well_up1; player/ hw_camel_step1-4, hw_day1, hw_digger_breach1-3,
hw_digger_dive1-3, hw_digger_paws1-4, hw_digger_rock1-3, hw_drained1, hw_dried_burn1, hw_dried_creak1-4,
hw_dried_grab1-2, hw_dried_hit1-3, hw_dried_kneel1-2, hw_dried_step1-6, hw_dried_stop1-2, hw_dried_wake1-2,
hw_drink1-3, hw_dust_cough1-3, hw_ear_down1, hw_ear_up1, hw_faint1, hw_flat_stone1-2, hw_found1, hw_furrow_start1-2,
hw_furrow_stop1-3, hw_hare_run1-3, hw_land_sand1-2, hw_lizard_run1-3, hw_long_away1, hw_long_break1-2, hw_long_dig1,
hw_long_fall1-2, hw_long_far1-3, hw_long_hop1-6, hw_long_ring1, hw_long_rise1-2, hw_needle_in1, hw_needle_out1,
hw_needle_swing1-4, hw_needle_wide1, hw_pant1-3, hw_scorpion_rattle1-3, hw_scorpion_run1-4, hw_scorpion_sting1-2,
hw_shiver1-2, hw_step_board1-4, hw_step_clay1-6, hw_step_pipe1-6, hw_step_rock1-6, hw_step_salt1-6, hw_step_sand1-6,
hw_step_sand_run1-4, hw_step_shoes1-4, hw_step_wet1-4, hw_stomach1-2, hw_stung1, hw_thirst1-3, hw_vulture_up1-2,
hw_vulture_wing1-3, hw_waver_climb1-4, hw_waver_dug1, hw_waver_fold1, hw_waver_open1, hw_waver_shut1-2,
hw_waver_sleeve1-3; item/ hw_bottle_open1-2, hw_cactus1-2, hw_canister1, hw_canteen1, hw_flare1-2, hw_flare_load1,
hw_goggles1, hw_lamp1, hw_map1, hw_match1, hw_note1-2, hw_spear1-2, hw_spear_hit1-2, hw_spill1-2, hw_wear1-3.

### Same Time Tomorrow town, watches, bridge, tower, who walks there (26.14)

tools/gen-tm-sounds.py (321 files, seeded): oscillators, noise and simple resonators, no recordings and no samples. The two
tunes (the waltz on box, cards and in every hum, and the dance on the radio, ambient/tm_radio1) are our own. What each is for: tools/creature-sounds/sametimetomorrow-sounds.md.

Seamless loops: ambient/ bed_tm_after1, bed_tm_cellar1, bed_tm_day1, bed_tm_dusk1, bed_tm_gorge1, bed_tm_in1,
bed_tm_mist1, bed_tm_morning1, bed_tm_night1, bed_tm_rain1, bed_tm_rain_in1, bed_tm_tower1, tm_radio1,
tm_radio_near1; block/ tm_alarm_ring1, tm_alarm_tick1, tm_bridge_down1, tm_bridge_up1, tm_button_hum1, tm_fridge1,
tm_phone_line1, tm_phone_ring1, tm_pin_pull1, tm_projector1, tm_strong_open_tick1, tm_tap1, tm_wheel1,
tm_wheel_strain1, tm_winch1; player/ tm_gas_lamp_hum1;

The rest: ambient/ tm_after_bicycle1, tm_after_birds1-3, tm_after_car1-2, tm_after_dog1-2, tm_after_door1-2,
tm_after_people1-2, tm_all_fall1, tm_all_turn1, tm_church_bell1-2, tm_gust1-3, tm_lamps_out1, tm_leaves1-3,
tm_mist_road1, tm_pigeons1-3, tm_pigeons_up1-2, tm_power_on1, tm_power_out1, tm_scare_bed1, tm_scare_sits1,
tm_scare_wardrobe1, tm_scare_window1, tm_washing1-3; block/ tm_alarm_end1, tm_alarm_set1-2, tm_anvil1-3,
tm_board_break1-2, tm_board_hit1-3, tm_board_nail1-4, tm_box_locked1-2, tm_bridge_key1, tm_bridge_land1,
tm_bridge_let1, tm_bridge_shut1, tm_bridge_start1, tm_button_down1-2, tm_button_up1-2, tm_cover_break1-2,
tm_cover_creak1-2, tm_cover_set1, tm_crank_in1, tm_deck_slide1, tm_door_force1, tm_door_try1-3, tm_drawer1-3,
tm_hide_bed1-2, tm_hide_bin1-2, tm_hide_curtain1-2, tm_hide_wardrobe1-2, tm_knock_glass1-2, tm_knock_metal1-2,
tm_knock_wood1-2, tm_phone_down1, tm_phone_steps1, tm_phone_up1, tm_pin_in1, tm_pin_out1, tm_radio_off1,
tm_screen_door1-3, tm_sheet_off1, tm_sheet_on1, tm_shop_bell1-2, tm_strong_open1, tm_strong_shut1, tm_strong_wait1,
tm_tap_drip1-4, tm_tap_turn1-2, tm_tin_line1-3, tm_tin_set1, tm_tower_midnight1, tm_tower_stroke1-3,
tm_tower_stroke_far1-3, tm_tower_warn1, tm_unlock1-2, tm_wheel_stop1, tm_winch_stop1-2; player/ tm_a2_hum1-2,
tm_a2_step1-5, tm_a3_head1-3, tm_a3_hum1-2, tm_a3_reach1-2, tm_a3_step1-5, tm_a4_hum1-2, tm_a4_run1-4,
tm_a4_step1-5, tm_a4_turn1-2, tm_a5_bend1-2, tm_a5_hum1-2, tm_a5_step1-5, tm_broom1-4, tm_card_bridge1,
tm_card_home1, tm_card_tomorrow1, tm_caught1, tm_dawn1, tm_fall_asleep1, tm_falls_in1-2, tm_fold1-3, tm_fold_heavy1,
tm_fold_paper1-2, tm_found1, tm_gas_lamp1-2, tm_get_up1, tm_heap1, tm_keys1-3, tm_lamplighter_step1-4,
tm_landlady_door1, tm_landlady_hum1-2, tm_landlady_step1-4, tm_letter1-2, tm_letter_slot1-2, tm_letter_slot_shut1-2,
tm_lie_down1, tm_photo1, tm_pole1-3, tm_postman_bag1-2, tm_postman_paper1-3, tm_postman_step1-4, tm_river1,
tm_scrabble1-3, tm_sheets1-3, tm_stand_up1-2, tm_watch_many1-2, tm_watch_ring1, tm_watch_second1-4, tm_watch_stop1,
tm_watch_tick1-4, tm_watch_wind1-2, tm_woken1; item/ tm_battery1, tm_chalk1-3, tm_diary_open1, tm_diary_page1-3,
tm_diary_shut1, tm_hit_iron1-3, tm_hit_knife1-2, tm_hit_pan1-2, tm_lamp1-2, tm_note1-3, tm_pencil1-4,
tm_pin_stick1-2, tm_plate1-3, tm_swing1-3, tm_take1, tm_taken1, tm_wear1-3.

### Going Up lift, floors, key, who else is there (26.15)

tools/gen-gu-sounds.py (510 files, seeded): oscillators, noise and simple resonators, no recordings and no samples. The two
tune of the lift (ambient/gu_tune1, gu_tune_worn1, both cards) is our own. What each is for: tools/creature-sounds/goingup-sounds.md.

Seamless loops: ambient/ bed_gu_archive1, bed_gu_baths1, bed_gu_dark1, bed_gu_flats1, bed_gu_hotel1,
bed_gu_kitchens1, bed_gu_landing1, bed_gu_lobby1, bed_gu_morning1, bed_gu_museum1, bed_gu_offices1,
bed_gu_overgrown1, bed_gu_roof1, bed_gu_shaft1, bed_gu_thirteen1, bed_gu_windy1, bed_gu_works1, bed_gu_wrong1,
gu_sleepers1, gu_tune1, gu_tune_worn1; block/ gu_close_hold1, gu_doors_many1, gu_doors_roll1, gu_down_rattle1,
gu_fall1, gu_lamp_flicker1, gu_lamp_hum1, gu_lift_far1, gu_lift_hum1, gu_lift_idle1, gu_machine_hum1,
gu_phone_lift1, gu_phone_line1, gu_phone_ring1, gu_phone_ring_far1, gu_phone_swing1, gu_steam1, gu_water_run1,
gu_winding1; player/ gu_above_chase1, gu_bather_chase1, gu_caller_chase1, gu_concierge_chase1, gu_dark_chase1,
gu_dark_light1, gu_doorman_chase1, gu_guest_chase1, gu_heart1, gu_hide_breath1, gu_pair_chase1, gu_pair_needles1,
gu_porter_chase1, gu_slow_chase1, gu_slow_rain1, gu_usher_beam1, gu_usher_chase1, gu_wall_chase1, gu_wall_slide1;
item/ gu_windup_ring1.

The rest: ambient/ gu_gust1-3, gu_gust_window1-3, gu_house_groan1-3, gu_house_pipe1-3, gu_house_rope1-2,
gu_house_vent1-2, gu_scare_behind1, gu_scare_empty1, gu_scare_far1, gu_scare_glass1, gu_scare_handle1,
gu_scare_mirror1, gu_scare_next1-2, gu_scare_plan1, gu_tune_dies1, gu_tune_on1; block/ gu_bell1-2, gu_bell_wrong1,
gu_board1-6, gu_board_soft1-2, gu_board_wrong1, gu_box1-2, gu_brakes1, gu_button_lit1, gu_button_locked1-3,
gu_button_press1-2, gu_call1, gu_cup1, gu_dial1-3, gu_door_brick1, gu_door_heavy1-2, gu_door_oiled1-2,
gu_door_open1-3, gu_door_shut1-3, gu_doors_blocked1-3, gu_doors_fingers1-3, gu_doors_hit1-3, gu_doors_open1,
gu_doors_push1-2, gu_doors_shut1-2, gu_drain1, gu_drawer1-3, gu_duct_grille1, gu_fall_start1, gu_fuse_blow1-2,
gu_fuse_in1, gu_fuse_last1, gu_fusebox_open1, gu_glass_break1-2, gu_glass_hatch1, gu_glass_tap1-2, gu_hatch1,
gu_hide_cart1-2, gu_hide_curtain1-2, gu_hide_desk1-2, gu_hide_locker1-2, gu_hide_wardrobe1-2, gu_knock_roof1-2,
gu_lamp_back1, gu_lamp_break1-2, gu_lamp_fail1, gu_lamp_on1-3, gu_lamp_out1-3, gu_land1, gu_lift_leaves1,
gu_lift_pass1-4, gu_lift_start1, gu_lift_stop1, gu_lock_no1-2, gu_lock_open1-2, gu_machine_coin1-3,
gu_machine_drop1-2, gu_machine_no1, gu_panel_all1, gu_panel_key1, gu_panel_turn1, gu_panel_up1-2, gu_phone_down1,
gu_phone_plug1, gu_phone_up1, gu_power_off1, gu_power_on1, gu_refuse1, gu_revolve1, gu_revolve_no1-2,
gu_roof_walk1-2, gu_rope_break1, gu_rope_hum1, gu_rope_strain1-3, gu_rope_strand1-3, gu_safe_no1, gu_safe_open1,
gu_safe_tick1-4, gu_sensor1-3, gu_shelf1-2, gu_sparks1-3, gu_steam_burst1-2, gu_stuck1, gu_switch1-2, gu_valve1,
gu_window_bang1-2; player/ gu_above_climb1, gu_above_crawl1-5, gu_above_drop1-2, gu_above_dust1-3, gu_above_hard1-2,
gu_above_panel1-2, gu_above_step1-4, gu_bather_drain1-3, gu_bather_dry1-4, gu_bather_goggles1, gu_bather_out1-2,
gu_bather_under1-2, gu_bather_wet1-5, gu_caller_cord1-3, gu_caller_dead1, gu_caller_out1, gu_caller_step1-5,
gu_card_ground1, gu_card_night1, gu_caught1, gu_concierge_bell1-2, gu_concierge_bow1, gu_concierge_keys1-3,
gu_concierge_open1-2, gu_concierge_pick1, gu_concierge_step1-5, gu_dark_bulbs1-3, gu_dark_step1-4, gu_dark_takes1,
gu_door_break1, gu_door_burst1-3, gu_doorman_handles1, gu_doorman_knock1-3, gu_doorman_none1, gu_doorman_open1-2,
gu_doorman_shut1-2, gu_doorman_through1-3, gu_dragged_out1, gu_duct1-5, gu_found1, gu_get_up1, gu_guest_bow1,
gu_guest_fold1-2, gu_guest_lamp1-3, gu_guest_step1-5, gu_hit1-3, gu_landing1, gu_lie_down1, gu_look_in1-2,
gu_lost_you1-2, gu_noticed1-3, gu_operator1-6, gu_operator_hm1-3, gu_operator_sigh1, gu_operator_you1,
gu_pair_free1, gu_pair_scarf1-3, gu_pair_step_a1-4, gu_pair_step_b1-4, gu_pair_tangle1-2, gu_porter_cases1-3,
gu_porter_crash1-2, gu_porter_lid1-2, gu_porter_slide1-2, gu_porter_step1-5, gu_reach1-3, gu_safe_now1,
gu_sleeper_stirs1-3, gu_sleeper_wakes1, gu_slow_door1, gu_slow_lost1, gu_slow_step1-5, gu_stagger1-3,
gu_step_deep1-4, gu_step_water1-6, gu_thirteen_in1, gu_usher_found1, gu_usher_punch1-3, gu_usher_step1-5, gu_wake1,
gu_wall_corner1-3, gu_wall_flat1, gu_wall_peel1-2, gu_wall_tear1-2; item/ gu_bar_hit1-3, gu_battery1, gu_card1-2,
gu_chalk1-3, gu_extinguisher1-2, gu_fuse1, gu_key_bell1-3, gu_key_g1, gu_key_got1, gu_key_halves1, gu_key_hang1,
gu_key_land1-3, gu_key_master1, gu_key_quiet1, gu_key_small1, gu_key_throw1, gu_key_tinkle1-5, gu_oil1-2, gu_page1,
gu_plan1-2, gu_plaster1, gu_slippers1, gu_swing1-3, gu_token1-3, gu_torch1-2, gu_torch_low1, gu_umbrella_block1-2,
gu_umbrella_open1, gu_wear1-2, gu_wedge_in1-2, gu_wedge_out1, gu_weight_down1, gu_weight_step1-4, gu_weight_up1,
gu_whistle1-2, gu_windup1, gu_windup_end1.

### Going Up, the tower: its monsters

tools/gen-gu-tower-sounds.py (1556 files, seeded): mob/gu_t01_tell1 to mob/gu_t99_chase1, all synthesized for this game: oscillators,
noise and resonators, no recordings and no samples. What each monster is made of: tools/creature-sounds/goingup-tower-sounds.md.

## Sources

| Pack | Author | License | Page |
|---|---|---|---|
| Loopable Dungeon Ambience | JaggedStone | CC0 1.0 | https://opengameart.org/content/loopable-dungeon-ambience |
| Dripping water loop | qubodup | CC0 1.0 | https://opengameart.org/content/dripping-water-loop |
| 37 hits/punches | qubodup | CC0 1.0 | https://opengameart.org/content/37-hitspunches |
| 100 CC0 SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/100-cc0-sfx |
| Fantasy Sound Effects (Tinysized SFX) | Vehicle | CC0 1.0 | https://opengameart.org/content/fantasy-sound-effects-tinysized-sfx |
| Swishes Sound Pack | artisticdude | CC0 1.0 | https://opengameart.org/content/swishes-sound-pack |
| 50 RPG sound effects | Kenney (kenney.nl) | CC0 1.0 | https://opengameart.org/content/50-rpg-sound-effects |
| 100 CC0 metal and wood SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/100-cc0-metal-and-wood-sfx |
| open chest SFX | Oiboo | CC0 1.0 | https://opengameart.org/content/open-chest-sfx |
| 75 CC0 breaking / falling / hit sfx | rubberduck | CC0 1.0 | https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx |
| Different steps on wood, stone, leaves, gravel and mud | TinyWorlds | CC0 1.0 | https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud |
| 42 Snow and Gravel Footsteps | qubodup (recorded by Corsica_S) | CC0 1.0 | https://opengameart.org/content/42-snow-and-gravel-footsteps |
| Water Splash and sand footsteps | Peludo | CC0 1.0 | https://opengameart.org/content/water-splash-and-sand-footsteps |
| 80 CC0 RPG SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/80-cc0-rpg-sfx |
| 35 wooden cracks/hits/destructions | qubodup | CC0 1.0 | https://opengameart.org/content/35-wooden-crackshitsdestructions |
| Fire Crackling | AntumDeluge | CC0 1.0 | https://opengameart.org/content/fire-crackling |
| Fireplace Sound loop | PagDev | CC0 1.0 | https://opengameart.org/content/fireplace-sound-loop |
| Medieval sound effects - Weapon Textures | Ben Jaszczak & Brian Nelson (submitted by MedicineStorm) | CC0 1.0 | https://opengameart.org/content/medieval-sound-effects-weapon-textures |
| 80 CC0 creature SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/80-cc0-creature-sfx |
| RPG Sound Pack | artisticdude | CC0 1.0 | https://opengameart.org/content/rpg-sound-pack |
| Liquid Bottle Drink Set | qubodup | CC0 1.0 | https://opengameart.org/content/liquid-bottle-drink-set |
| 7 Eating Crunches | StarNinjas | CC0 1.0 | https://opengameart.org/content/7-eating-crunches |
| Pop sounds | cogitollc | CC0 1.0 | https://opengameart.org/content/pop-sounds |
| 40 CC0 water / splash / slime SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/40-cc0-water-splash-slime-sfx |
| Zombies Sound Pack | artisticdude | CC0 1.0 | https://opengameart.org/content/zombies-sound-pack |
| Undead Moans | AntumDeluge | CC0 1.0 | https://opengameart.org/content/undead-moans |
| Thwack Sounds | AntumDeluge | CC0 1.0 | https://opengameart.org/content/thwack-sounds |
| Hurt Sound Effects | EZduzziteh | CC0 1.0 | https://opengameart.org/content/hurt-sound-effects |
| Chunky Explosion | Joth | CC0 1.0 | https://opengameart.org/content/chunky-explosion |
| Explosions | EZduzziteh | CC0 1.0 | https://opengameart.org/content/explosions-4 |
| 25 CC0 bang / firework SFX | rubberduck | CC0 1.0 | https://opengameart.org/content/25-cc0-bang-firework-sfx |
| Muffled Distant Explosion | NenadSimic | CC0 1.0 | https://opengameart.org/content/muffled-distant-explosion |
| Bell dings/chimes | PWL | CC0 1.0 | https://opengameart.org/content/bell-dingschimes |
| Fantozzi's Footsteps (Grass/Sand & Stone) | qubodup (recorded by Fantozzi) | CC0 1.0 | https://opengameart.org/content/fantozzis-footsteps-grasssand-stone |
| Walking on snow sound | IgnasD | CC0 1.0 | https://opengameart.org/content/walking-on-snow-sound |
| 100 CC0 SFX #2 | rubberduck | CC0 1.0 | https://opengameart.org/content/100-cc0-sfx-2 |
| 51 UI sound effects (buttons, switches and clicks) | Kenney (kenney.nl) | CC0 1.0 | https://opengameart.org/content/51-ui-sound-effects-buttons-switches-and-clicks |
| Rain + Long Thunder | WuxiaScrub | CC0 1.0 | https://opengameart.org/content/rain-long-thunder |

## Files

| File | Source file | Pack | Author | License |
|---|---|---|---|---|
| ambient/cave1.ogg | dungeon_ambient_1.ogg (from 7s) | [Loopable Dungeon Ambience](https://opengameart.org/content/loopable-dungeon-ambience) | JaggedStone | CC0 1.0 |
| ambient/cave2.ogg | dungeon_ambient_1.ogg (from 14s) | [Loopable Dungeon Ambience](https://opengameart.org/content/loopable-dungeon-ambience) | JaggedStone | CC0 1.0 |
| ambient/cave3.ogg | dungeon_ambient_1.ogg (from 41s) | [Loopable Dungeon Ambience](https://opengameart.org/content/loopable-dungeon-ambience) | JaggedStone | CC0 1.0 |
| ambient/cave4.ogg | dungeon_ambient_1.ogg (from 56s) | [Loopable Dungeon Ambience](https://opengameart.org/content/loopable-dungeon-ambience) | JaggedStone | CC0 1.0 |
| ambient/cave5.ogg | dungeon_ambient_1.ogg (from 77s) | [Loopable Dungeon Ambience](https://opengameart.org/content/loopable-dungeon-ambience) | JaggedStone | CC0 1.0 |
| ambient/cave6.ogg | atmosbasement.mp3_.flac (from 7.5s) | [Dripping water loop](https://opengameart.org/content/dripping-water-loop) | qubodup | CC0 1.0 |
| attack/crit1.ogg | hit01.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/crit2.ogg | hit12.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/knockback1.ogg | hit05.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/knockback2.ogg | hit08.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/nodamage1.ogg | hit_03.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) | rubberduck | CC0 1.0 |
| attack/nodamage2.ogg | hit_04.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) | rubberduck | CC0 1.0 |
| attack/strong1.ogg | hit03.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/strong2.ogg | hit06.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/strong3.ogg | hit07.mp3.flac | [37 hits/punches](https://opengameart.org/content/37-hitspunches) | qubodup | CC0 1.0 |
| attack/sweep1.ogg | tube-plastic-whoosh-01.wav | [Fantasy Sound Effects (Tinysized SFX)](https://opengameart.org/content/fantasy-sound-effects-tinysized-sfx) | Vehicle | CC0 1.0 |
| attack/sweep2.ogg | tube-plastic-whoosh-02.wav | [Fantasy Sound Effects (Tinysized SFX)](https://opengameart.org/content/fantasy-sound-effects-tinysized-sfx) | Vehicle | CC0 1.0 |
| attack/sweep3.ogg | tin-whistle-whoosh-01.wav | [Fantasy Sound Effects (Tinysized SFX)](https://opengameart.org/content/fantasy-sound-effects-tinysized-sfx) | Vehicle | CC0 1.0 |
| attack/weak1.ogg | swish-3.wav | [Swishes Sound Pack](https://opengameart.org/content/swishes-sound-pack) | artisticdude | CC0 1.0 |
| attack/weak2.ogg | swish-9.wav | [Swishes Sound Pack](https://opengameart.org/content/swishes-sound-pack) | artisticdude | CC0 1.0 |
| block/chest_close1.ogg | doorClose_3.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/chest_close2.ogg | wood_slam_04.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/chest_open1.ogg | wooded_box_open.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) | rubberduck | CC0 1.0 |
| block/door_iron_close1.ogg | metal_close_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/door_iron_close2.ogg | metal_slam_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/door_iron_open1.ogg | metal_open_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/door_wood_close1.ogg | doorClose_1.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/door_wood_close2.ogg | doorClose_2.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/door_wood_close3.ogg | doorClose_4.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/door_wood_open1.ogg | doorOpen_1.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/door_wood_open2.ogg | doorOpen_2.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| block/trapdoor_close1.ogg | wood_close_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/trapdoor_close2.ogg | wood_close_02.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/trapdoor_open1.ogg | door_open_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| block/trapdoor_open2.ogg | wood_slam_02.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| dig/glass1.ogg | bfh1_glass_breaking_02.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) | rubberduck | CC0 1.0 |
| dig/glass2.ogg | bfh1_glass_breaking_05.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) | rubberduck | CC0 1.0 |
| dig/glass3.ogg | bfh1_glass_breaking_01.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) | rubberduck | CC0 1.0 |
| dig/grass1.ogg | granular rebuild: leaves01-02, Corsica gravel 09-12 | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/grass2.ogg | granular rebuild: leaves01-02, Corsica gravel 09-12 | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/grass3.ogg | granular rebuild: leaves01-02, Corsica gravel 09-12 | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/grass4.ogg | granular rebuild: leaves01-02, Corsica gravel 09-12 | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/gravel1.ogg | granular rebuild: Corsica gravel 01-18 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/gravel2.ogg | granular rebuild: Corsica gravel 01-18 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/gravel3.ogg | granular rebuild: Corsica gravel 01-18 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/gravel4.ogg | granular rebuild: Corsica gravel 01-18 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| dig/sand1.ogg | sand_footsteps_0.mp3 (from 0.17s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| dig/sand2.ogg | sand_footsteps_0.mp3 (from 1.41s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| dig/sand3.ogg | sand_footsteps_0.mp3 (from 4.41s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| dig/stone1.ogg | granular rebuild: Corsica gravel 01-08, bfh1_rock_breaking/falling, sfx100v2_stones_01-03 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | see packs | CC0 1.0 |
| dig/stone2.ogg | granular rebuild: Corsica gravel 01-08, bfh1_rock_breaking/falling, sfx100v2_stones_01-03 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | see packs | CC0 1.0 |
| dig/stone3.ogg | granular rebuild: Corsica gravel 01-08, bfh1_rock_breaking/falling, sfx100v2_stones_01-03 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | see packs | CC0 1.0 |
| dig/stone4.ogg | granular rebuild: Corsica gravel 01-08, bfh1_rock_breaking/falling, sfx100v2_stones_01-03 | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | see packs | CC0 1.0 |
| dig/wood1.ogg | granular rebuild: crack01-09, impactwood02/08/09, wood_breaking_01-02, wood_cracking_01-04 | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup); [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | see packs | CC0 1.0 |
| dig/wood2.ogg | granular rebuild: crack01-09, impactwood02/08/09, wood_breaking_01-02, wood_cracking_01-04 | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup); [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | see packs | CC0 1.0 |
| dig/wood3.ogg | granular rebuild: crack01-09, impactwood02/08/09, wood_breaking_01-02, wood_cracking_01-04 | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup); [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | see packs | CC0 1.0 |
| dig/wood4.ogg | granular rebuild: crack01-09, impactwood02/08/09, wood_breaking_01-02, wood_cracking_01-04 | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup); [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | see packs | CC0 1.0 |
| fire/fire1.ogg | fire-1.ogg | [Fire Crackling](https://opengameart.org/content/fire-crackling) | AntumDeluge | CC0 1.0 |
| fire/fire2.ogg | fire-1.ogg (from 1.8s) | [Fire Crackling](https://opengameart.org/content/fire-crackling) | AntumDeluge | CC0 1.0 |
| fire/fire3.ogg | fire.wav (from 5s) | [Fireplace Sound loop](https://opengameart.org/content/fireplace-sound-loop) | PagDev | CC0 1.0 |
| item/bow_hit1.ogg | wood_hit_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| item/bow_hit2.ogg | wood_hit_03.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| item/bow_hit3.ogg | wood_hit_04.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) | rubberduck | CC0 1.0 |
| item/bow_shoot1.ogg | English Longbow Shoot.wav (from 0.08s) | [Medieval sound effects - Weapon Textures](https://opengameart.org/content/medieval-sound-effects-weapon-textures) | Ben Jaszczak & Brian Nelson (submitted by MedicineStorm) | CC0 1.0 |
| item/bow_shoot2.ogg | English Longbow Shoot.wav (from 1.23s) | [Medieval sound effects - Weapon Textures](https://opengameart.org/content/medieval-sound-effects-weapon-textures) | Ben Jaszczak & Brian Nelson (submitted by MedicineStorm) | CC0 1.0 |
| item/bow_shoot3.ogg | Scythian Recurve Shoot.wav (from 3.38s) | [Medieval sound effects - Weapon Textures](https://opengameart.org/content/medieval-sound-effects-weapon-textures) | Ben Jaszczak & Brian Nelson (submitted by MedicineStorm) | CC0 1.0 |
| item/break1.ogg | crack05.mp3.flac | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) | qubodup | CC0 1.0 |
| item/break2.ogg | crack01.mp3.flac | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) | qubodup | CC0 1.0 |
| item/burp1.ogg | burp_01.ogg | [80 CC0 creature SFX](https://opengameart.org/content/80-cc0-creature-sfx) | rubberduck | CC0 1.0 |
| item/burp2.ogg | burp.wav | [RPG Sound Pack](https://opengameart.org/content/rpg-sound-pack) | artisticdude | CC0 1.0 |
| item/drink1.ogg | swallow-01.flac | [Liquid Bottle Drink Set](https://opengameart.org/content/liquid-bottle-drink-set) | qubodup | CC0 1.0 |
| item/drink2.ogg | swallow-03.flac | [Liquid Bottle Drink Set](https://opengameart.org/content/liquid-bottle-drink-set) | qubodup | CC0 1.0 |
| item/drink3.ogg | swallow-04.flac | [Liquid Bottle Drink Set](https://opengameart.org/content/liquid-bottle-drink-set) | qubodup | CC0 1.0 |
| item/eat1.ogg | crunch.1.ogg (from 0.52s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/eat2.ogg | crunch.2.ogg (from 0.31s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/eat3.ogg | crunch.3.ogg (from 0.13s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/eat4.ogg | crunch.4.ogg (from 0.08s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/eat5.ogg | crunch.5.ogg (from 0.29s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/eat6.ogg | crunch.6.ogg (from 0.12s) | [7 Eating Crunches](https://opengameart.org/content/7-eating-crunches) | StarNinjas | CC0 1.0 |
| item/pickup1.ogg | pop1.ogg | [Pop sounds](https://opengameart.org/content/pop-sounds) | cogitollc | CC0 1.0 |
| item/pickup2.ogg | pop2.ogg | [Pop sounds](https://opengameart.org/content/pop-sounds) | cogitollc | CC0 1.0 |
| item/pickup3.ogg | pop3.ogg | [Pop sounds](https://opengameart.org/content/pop-sounds) | cogitollc | CC0 1.0 |
| liquid/bubble1.ogg | bubble_01.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) | rubberduck | CC0 1.0 |
| liquid/bubble2.ogg | bubble_02.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) | rubberduck | CC0 1.0 |
| liquid/bubble3.ogg | bubble_03.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) | rubberduck | CC0 1.0 |
| liquid/splash1.ogg | splash_01.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) | rubberduck | CC0 1.0 |
| liquid/splash2.ogg | splash_02.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) | rubberduck | CC0 1.0 |
| mob/scream1.ogg | scream_01.ogg | [80 CC0 creature SFX](https://opengameart.org/content/80-cc0-creature-sfx) | rubberduck | CC0 1.0 |
| mob/scream2.ogg | scream_02.ogg | [80 CC0 creature SFX](https://opengameart.org/content/80-cc0-creature-sfx) | rubberduck | CC0 1.0 |
| player/fall_big1.ogg | granular rebuild: hit02/hit15 + Corsica gravel grains | [37 hits/punches](https://opengameart.org/content/37-hitspunches) (qubodup); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| player/fall_big2.ogg | granular rebuild: hit02/hit15 + Corsica gravel grains | [37 hits/punches](https://opengameart.org/content/37-hitspunches) (qubodup); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| player/fall_small1.ogg | granular rebuild: hit23/hit30 + Corsica gravel grains | [37 hits/punches](https://opengameart.org/content/37-hitspunches) (qubodup); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| player/fall_small2.ogg | granular rebuild: hit23/hit30 + Corsica gravel grains | [37 hits/punches](https://opengameart.org/content/37-hitspunches) (qubodup); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup, recorded by Corsica_S) | see packs | CC0 1.0 |
| random/explode1.ogg | Chunky Explosion.mp3 | [Chunky Explosion](https://opengameart.org/content/chunky-explosion) | Joth | CC0 1.0 |
| random/explode2.ogg | explosion1_0.ogg | [Explosions](https://opengameart.org/content/explosions-4) | EZduzziteh | CC0 1.0 |
| random/explode3.ogg | bang_06.ogg layered over nenadsimic muffled distant explosion.ogg | [25 CC0 bang / firework SFX](https://opengameart.org/content/25-cc0-bang-firework-sfx) + [Muffled Distant Explosion](https://opengameart.org/content/muffled-distant-explosion) | rubberduck + NenadSimic | CC0 1.0 |
| random/explode4.ogg | bang_09.ogg layered over nenadsimic muffled distant explosion.ogg | [25 CC0 bang / firework SFX](https://opengameart.org/content/25-cc0-bang-firework-sfx) + [Muffled Distant Explosion](https://opengameart.org/content/muffled-distant-explosion) | rubberduck + NenadSimic | CC0 1.0 |
| random/levelup1.ogg | bell_ding2.wav | [Bell dings/chimes](https://opengameart.org/content/bell-dingschimes) | PWL | CC0 1.0 |
| random/orb1.ogg | bell_ding1.wav | [Bell dings/chimes](https://opengameart.org/content/bell-dingschimes) | PWL | CC0 1.0 |
| step/cloth1.ogg | cloth1.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| step/cloth2.ogg | cloth2.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| step/cloth3.ogg | cloth3.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| step/cloth4.ogg | cloth4.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| step/grass1.ogg | Fantozzi-SandL1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/grass2.ogg | Fantozzi-SandL2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/grass3.ogg | Fantozzi-SandL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/grass4.ogg | Fantozzi-SandR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/grass5.ogg | Fantozzi-SandR2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/grass6.ogg | Fantozzi-SandR3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/gravel1.ogg | gravel.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) | TinyWorlds | CC0 1.0 |
| step/gravel2.ogg | Corsica_S-Walking_on_snow_covered_gravel_01.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) | qubodup (recorded by Corsica_S) | CC0 1.0 |
| step/gravel3.ogg | Corsica_S-Walking_on_snow_covered_gravel_04.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) | qubodup (recorded by Corsica_S) | CC0 1.0 |
| step/gravel4.ogg | Corsica_S-Walking_on_snow_covered_gravel_05.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) | qubodup (recorded by Corsica_S) | CC0 1.0 |
| step/sand1.ogg | sand_footsteps_0.mp3 (from 0.80s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| step/sand2.ogg | sand_footsteps_0.mp3 (from 2.00s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| step/sand3.ogg | sand_footsteps_0.mp3 (from 3.22s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| step/sand4.ogg | sand_footsteps_0.mp3 (from 5.05s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) | Peludo | CC0 1.0 |
| step/snow1.ogg | SnowWalk.ogg | [Walking on snow sound](https://opengameart.org/content/walking-on-snow-sound) | IgnasD | CC0 1.0 |
| step/snow2.ogg | SnowWalk2.ogg | [Walking on snow sound](https://opengameart.org/content/walking-on-snow-sound) | IgnasD | CC0 1.0 |
| step/snow3.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_03.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) | qubodup (recorded by Corsica_S) | CC0 1.0 |
| step/snow4.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_07.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) | qubodup (recorded by Corsica_S) | CC0 1.0 |
| step/stone1.ogg | Fantozzi-StoneL1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/stone2.ogg | Fantozzi-StoneL2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/stone3.ogg | Fantozzi-StoneL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/stone4.ogg | Fantozzi-StoneR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/stone5.ogg | Fantozzi-StoneR2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/stone6.ogg | Fantozzi-StoneR3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | qubodup (recorded by Fantozzi) | CC0 1.0 |
| step/wood1.ogg | wood01.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) | TinyWorlds | CC0 1.0 |
| step/wood2.ogg | wood02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) | TinyWorlds | CC0 1.0 |
| step/wood3.ogg | wood03.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) | TinyWorlds | CC0 1.0 |
| step/wood4.ogg | sfx100v2_footstep_wood_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) | rubberduck | CC0 1.0 |
| step/wood5.ogg | sfx100v2_footstep_wood_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) | rubberduck | CC0 1.0 |
| step/wood6.ogg | sfx100v2_footstep_wood_04.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) | rubberduck | CC0 1.0 |
| ui/click1.ogg | original, synthesised by tools/gen-ui-click.mjs | - | Bolt | same as the game |
| ui/click2.ogg | original, synthesised by tools/gen-ui-click.mjs | - | Bolt | same as the game |
| weapon/pistol1-3, rifle1-3, smg1-3, sniper1-3, shotgun1-3, launcher1-3, flame1-3 .ogg | original, synthesised by tools/gen-gunshots.mjs | - | Bolt | same as the game |
| weapon/reload1.ogg | metalClick.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| weapon/reload2.ogg | metalLatch.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | Kenney (kenney.nl) | CC0 1.0 |
| weather/rain_loop1.ogg | loop_rain.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) | rubberduck | CC0 1.0 |
| weather/thunder1.ogg | sfx100v2_thunder_01.ogg (from 0.6s) | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) | rubberduck | CC0 1.0 |
| weather/thunder2.ogg | rain-thunder.ogg (from 21.2s) | [Rain + Long Thunder](https://opengameart.org/content/rain-long-thunder) | WuxiaScrub | CC0 1.0 |

## Synthesized in code (no files)

random/fizz, liquid/lavapop, liquid/lava and liquid/water are not recordings:
they are generated at startup by src/world/FluidSounds.js (filtered noise,
swept sines and envelopes written for this game). They are original works of
this project; no third-party or Mojang audio was used or referenced as a file.

## Block sound groups (1.20)

Every block belongs to a sound group (src/core/audio/BlockSounds.js) with four sounds: break,
place, step and hit (the tick while mining). The vanilla-like groups stone, wood, gravel, grass,
sand and glass keep their dig/ and step/ files above (glass steps on the stone steps, as vanilla);
cloth and snow keep their step/ files. Everything else is new: public/sounds/block/<group>/
{break,place,step,hit}<n>.ogg, made by `tools/gen-block-sounds.py --src <unpacked packs>` from
CC0 packs already in the Sources table (every page lists CC0 as its only licence, rechecked
2026-12-08).
Processing: mono 44.1 kHz, 35 Hz high-pass, band shaping and resampling (pitch) per material,
events cut at their onsets, layered, trimmed, faded, loudness-matched (active RMS: step and hit
-17 dBFS, break and place -16) with a soft limiter under -1 dBFS, Ogg Vorbis quality 2.
"+ original thump" means a short low knock synthesized by the script (a falling sine and a 3 ms
noise click; original, no recording) is mixed under the recording. The anvil group plays the
metal files (volume 0.3, as vanilla); fluids use liquid/splash. No Mojang / Minecraft audio was
used or referenced.

| File | Source file(s) | Pack | License |
|---|---|---|---|
| block/stone/place1.ogg | bfh1_rock_falling_01.ogg, sfx100v2_stones_01.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/stone/place2.ogg | bfh1_rock_falling_03.ogg, sfx100v2_stones_02.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/stone/place3.ogg | bfh1_rock_falling_05.ogg, sfx100v2_stones_03.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/stone/hit1.ogg | Fantozzi-StoneL1.flac, sfx100v2_stones_01.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/stone/hit2.ogg | Fantozzi-StoneL3.flac, sfx100v2_stones_02.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/stone/hit3.ogg | Fantozzi-StoneR2.flac, sfx100v2_stones_03.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/wood/place1.ogg | wood_hit_02.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/wood/place2.ogg | wood_hit_05.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/wood/place3.ogg | wood_hit_08.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/wood/hit1.ogg | sfx100v2_footstep_wood_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/wood/hit2.ogg | sfx100v2_footstep_wood_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/wood/hit3.ogg | sfx100v2_footstep_wood_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/gravel/place1.ogg | Corsica_S-Walking_on_snow_covered_gravel_04.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/gravel/place2.ogg | Corsica_S-Walking_on_snow_covered_gravel_08.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/gravel/place3.ogg | Corsica_S-Walking_on_snow_covered_gravel_12.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/gravel/hit1.ogg | Corsica_S-Walking_on_snow_covered_gravel_02.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/gravel/hit2.ogg | Corsica_S-Walking_on_snow_covered_gravel_07.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/gravel/hit3.ogg | Corsica_S-Walking_on_snow_covered_gravel_12.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/grass/place1.ogg | Fantozzi-SandL1.flac, leaves01.ogg + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/grass/place2.ogg | Fantozzi-SandL2.flac, leaves02.ogg + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/grass/place3.ogg | Fantozzi-SandL3.flac, leaves01.ogg + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/grass/hit1.ogg | Fantozzi-SandR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/grass/hit2.ogg | Fantozzi-SandR2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/grass/hit3.ogg | Fantozzi-SandR3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/sand/place1.ogg | sand_footsteps_0.mp3 (from 0.17s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/sand/place2.ogg | sand_footsteps_0.mp3 (from 1.41s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/sand/place3.ogg | sand_footsteps_0.mp3 (from 4.41s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/sand/hit1.ogg | sand_footsteps_0.mp3 (from 0.80s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/sand/hit2.ogg | sand_footsteps_0.mp3 (from 2.00s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/sand/hit3.ogg | sand_footsteps_0.mp3 (from 3.22s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/glass/place1.ogg | bfh1_glass_hit_01.ogg, Fantozzi-StoneL1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/glass/place2.ogg | bfh1_glass_hit_02.ogg, Fantozzi-StoneL2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/glass/place3.ogg | bfh1_glass_hit_01.ogg, Fantozzi-StoneL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/glass/hit1.ogg | sfx100v2_glass_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/glass/hit2.ogg | sfx100v2_glass_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/glass/hit3.ogg | sfx100v2_glass_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/cloth/break1.ogg | cloth1.ogg, clothBelt.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/break2.ogg | cloth2.ogg, clothBelt2.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/break3.ogg | cloth3.ogg, clothBelt.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/place1.ogg | cloth2.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/place2.ogg | cloth3.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/place3.ogg | cloth4.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/hit1.ogg | cloth3.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/hit2.ogg | cloth4.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/cloth/hit3.ogg | cloth1.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/snow/break1.ogg | Corsica_S-Walking_on_snow_covered_gravel_01.flac, Corsica_S-Walking_on_snow_covered_gravel_02.flac, Corsica_S-Walking_on_snow_covered_gravel_03.flac, Corsica_S-Walking_on_snow_covered_gravel_04.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/break2.ogg | Corsica_S-Walking_on_snow_covered_gravel_05.flac, Corsica_S-Walking_on_snow_covered_gravel_06.flac, Corsica_S-Walking_on_snow_covered_gravel_07.flac, Corsica_S-Walking_on_snow_covered_gravel_08.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/break3.ogg | Corsica_S-Walking_on_snow_covered_gravel_09.flac, Corsica_S-Walking_on_snow_covered_gravel_10.flac, Corsica_S-Walking_on_snow_covered_gravel_11.flac, Corsica_S-Walking_on_snow_covered_gravel_12.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/place1.ogg | Corsica_S-Walking_on_snow_covered_gravel_13.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/place2.ogg | Corsica_S-Walking_on_snow_covered_gravel_14.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/place3.ogg | Corsica_S-Walking_on_snow_covered_gravel_15.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/hit1.ogg | Corsica_S-Walking_on_snow_covered_gravel_16.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/hit2.ogg | Corsica_S-Walking_on_snow_covered_gravel_17.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/snow/hit3.ogg | Corsica_S-Walking_on_snow_covered_gravel_18.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/step1.ogg | Corsica_S-Walking_on_snow_covered_gravel_03.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/step2.ogg | Corsica_S-Walking_on_snow_covered_gravel_07.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/step3.ogg | Corsica_S-Walking_on_snow_covered_gravel_11.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/step4.ogg | Corsica_S-Walking_on_snow_covered_gravel_15.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/break1.ogg | Corsica_S-Walking_on_snow_covered_gravel_01.flac, Corsica_S-Walking_on_snow_covered_gravel_02.flac, Corsica_S-Walking_on_snow_covered_gravel_03.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/break2.ogg | Corsica_S-Walking_on_snow_covered_gravel_04.flac, Corsica_S-Walking_on_snow_covered_gravel_05.flac, Corsica_S-Walking_on_snow_covered_gravel_06.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/break3.ogg | Corsica_S-Walking_on_snow_covered_gravel_07.flac, Corsica_S-Walking_on_snow_covered_gravel_08.flac, Corsica_S-Walking_on_snow_covered_gravel_09.flac, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/place1.ogg | Corsica_S-Walking_on_snow_covered_gravel_10.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/place2.ogg | Corsica_S-Walking_on_snow_covered_gravel_11.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/place3.ogg | Corsica_S-Walking_on_snow_covered_gravel_12.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/hit1.ogg | Corsica_S-Walking_on_snow_covered_gravel_14.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/hit2.ogg | Corsica_S-Walking_on_snow_covered_gravel_15.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/dirt/hit3.ogg | Corsica_S-Walking_on_snow_covered_gravel_16.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/leaves/step1.ogg | leaves01.ogg, Fantozzi-SandL1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/step2.ogg | leaves02.ogg, Fantozzi-SandL2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/step3.ogg | leaves01.ogg, Fantozzi-SandL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/step4.ogg | leaves02.ogg, Fantozzi-SandR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/break1.ogg | leaves01.ogg, leaves02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/break2.ogg | leaves01.ogg, leaves02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/break3.ogg | leaves01.ogg, leaves02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/place1.ogg | leaves02.ogg, Fantozzi-SandL3.flac + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/place2.ogg | leaves01.ogg, Fantozzi-SandR1.flac + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/place3.ogg | leaves02.ogg, Fantozzi-SandR2.flac + original thump | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/hit1.ogg | leaves01.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/hit2.ogg | leaves02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/leaves/hit3.ogg | leaves01.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds) | CC0 1.0 |
| block/metal/step1.ogg | footstep00.ogg, metal_sheet_01.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/metal/step2.ogg | footstep01.ogg, metal_sheet_02.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/metal/step3.ogg | footstep07.ogg, metal_sheet_03.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/metal/step4.ogg | footstep08.ogg, metal_sheet_04.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/metal/break1.ogg | metal_hit_01.ogg, bfh1_metal_hit_02.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/metal/break2.ogg | metal_hit_03.ogg, bfh1_metal_hit_04.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/metal/break3.ogg | metal_hit_04.ogg, bfh1_metal_hit_05.ogg | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/metal/place1.ogg | metal_sheet_01.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/metal/place2.ogg | metal_sheet_03.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/metal/place3.ogg | metal_sheet_05.ogg + original thump | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck) | CC0 1.0 |
| block/metal/hit1.ogg | bfh1_metal_hit_01.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/metal/hit2.ogg | bfh1_metal_hit_03.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/metal/hit3.ogg | bfh1_metal_hit_06.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/ice/step1.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_02.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/step2.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_06.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/step3.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_10.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/step4.ogg | Corsica_S-Walking_on_snow_covered_gravel_and_ice_14.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/break1.ogg | bfh1_glass_breaking_01.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_17.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/break2.ogg | bfh1_glass_breaking_03.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_18.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/break3.ogg | bfh1_glass_breaking_05.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_19.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/place1.ogg | bfh1_glass_hit_01.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_20.flac + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/place2.ogg | bfh1_glass_hit_02.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_21.flac + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/place3.ogg | bfh1_glass_hit_01.ogg, Corsica_S-Walking_on_snow_covered_gravel_and_ice_22.flac + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/ice/hit1.ogg | sfx100v2_glass_04.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/ice/hit2.ogg | sfx100v2_glass_05.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/ice/hit3.ogg | sfx100v2_glass_06.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/step1.ogg | sfx100v2_footstep_wet_01.ogg, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/step2.ogg | sfx100v2_footstep_wet_02.ogg, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/step3.ogg | sfx100v2_footstep_wet_03.ogg, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/step4.ogg | sfx100v2_footstep_wet_01.ogg, mud02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/break1.ogg | slime_03.ogg, mud02.ogg + original thump | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/break2.ogg | slime_09.ogg, mud02.ogg + original thump | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/break3.ogg | slime_13.ogg, mud02.ogg + original thump | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/place1.ogg | slime_05.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/place2.ogg | slime_11.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/place3.ogg | slime_15.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/mud/hit1.ogg | sfx100v2_footstep_wet_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/hit2.ogg | sfx100v2_footstep_wet_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/mud/hit3.ogg | sfx100v2_footstep_wet_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/bone/step1.ogg | sfx100v2_footstep_wood_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/bone/step2.ogg | sfx100v2_footstep_wood_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/bone/step3.ogg | sfx100v2_footstep_wood_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/bone/step4.ogg | sfx100v2_footstep_wood_04.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/bone/break1.ogg | wood_cracking_01.ogg, crack01.mp3.flac | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/break2.ogg | wood_cracking_02.ogg, crack03.mp3.flac | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/break3.ogg | wood_cracking_03.ogg, crack05.mp3.flac | [100 CC0 metal and wood SFX](https://opengameart.org/content/100-cc0-metal-and-wood-sfx) (rubberduck); [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/place1.ogg | impactwood03.mp3.flac + original thump | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/place2.ogg | impactwood09.mp3.flac + original thump | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/place3.ogg | impactwood15.mp3.flac + original thump | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/hit1.ogg | impactwood06.mp3.flac | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/hit2.ogg | impactwood12.mp3.flac | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/bone/hit3.ogg | impactwood21.mp3.flac | [35 wooden cracks/hits/destructions](https://opengameart.org/content/35-wooden-crackshitsdestructions) (qubodup) | CC0 1.0 |
| block/flesh/step1.ogg | slime_01.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/step2.ogg | slime_04.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/step3.ogg | slime_07.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/step4.ogg | slime_10.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/break1.ogg | slime_02.ogg, slime_06.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/break2.ogg | slime_08.ogg, slime_12.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/break3.ogg | slime_14.ogg, slime_16.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/place1.ogg | slime_03.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/place2.ogg | slime_09.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/place3.ogg | slime_15.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/hit1.ogg | slime_05.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/hit2.ogg | slime_11.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/flesh/hit3.ogg | slime_13.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/step1.ogg | Corsica_S-Walking_on_snow_covered_gravel_05.flac, slime_07.ogg | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/step2.ogg | Corsica_S-Walking_on_snow_covered_gravel_08.flac, slime_10.ogg | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/step3.ogg | Corsica_S-Walking_on_snow_covered_gravel_11.flac, slime_13.ogg | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/step4.ogg | Corsica_S-Walking_on_snow_covered_gravel_14.flac, slime_16.ogg | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/break1.ogg | slime_01.ogg, slime_02.ogg, slime_03.ogg, Corsica_S-Walking_on_snow_covered_gravel_01.flac, Corsica_S-Walking_on_snow_covered_gravel_02.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/break2.ogg | slime_05.ogg, slime_06.ogg, slime_07.ogg, Corsica_S-Walking_on_snow_covered_gravel_05.flac, Corsica_S-Walking_on_snow_covered_gravel_06.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/break3.ogg | slime_09.ogg, slime_10.ogg, slime_11.ogg, Corsica_S-Walking_on_snow_covered_gravel_09.flac, Corsica_S-Walking_on_snow_covered_gravel_10.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/place1.ogg | slime_04.ogg, Corsica_S-Walking_on_snow_covered_gravel_08.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/place2.ogg | slime_10.ogg, Corsica_S-Walking_on_snow_covered_gravel_09.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/place3.ogg | slime_14.ogg, Corsica_S-Walking_on_snow_covered_gravel_10.flac + original thump | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/biomass/hit1.ogg | Corsica_S-Walking_on_snow_covered_gravel_11.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/biomass/hit2.ogg | Corsica_S-Walking_on_snow_covered_gravel_12.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/biomass/hit3.ogg | Corsica_S-Walking_on_snow_covered_gravel_13.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/step1.ogg | Fantozzi-StoneL2.flac, Corsica_S-Walking_on_snow_covered_gravel_01.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/step2.ogg | Fantozzi-StoneL3.flac, Corsica_S-Walking_on_snow_covered_gravel_05.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/step3.ogg | Fantozzi-StoneR1.flac, Corsica_S-Walking_on_snow_covered_gravel_09.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/step4.ogg | Fantozzi-StoneR2.flac, Corsica_S-Walking_on_snow_covered_gravel_13.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/break1.ogg | bfh1_rock_breaking_01.ogg, bfh1_rock_breaking_02.ogg, bfh1_rock_breaking_03.ogg, Corsica_S-Walking_on_snow_covered_gravel_01.flac, Corsica_S-Walking_on_snow_covered_gravel_02.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/break2.ogg | bfh1_rock_breaking_01.ogg, bfh1_rock_breaking_02.ogg, bfh1_rock_breaking_03.ogg, Corsica_S-Walking_on_snow_covered_gravel_02.flac, Corsica_S-Walking_on_snow_covered_gravel_03.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/break3.ogg | bfh1_rock_breaking_01.ogg, bfh1_rock_breaking_02.ogg, bfh1_rock_breaking_03.ogg, Corsica_S-Walking_on_snow_covered_gravel_03.flac, Corsica_S-Walking_on_snow_covered_gravel_04.flac | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck); [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/place1.ogg | bfh1_rock_falling_02.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hellrock/place2.ogg | bfh1_rock_falling_04.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hellrock/place3.ogg | bfh1_rock_falling_07.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hellrock/hit1.ogg | Corsica_S-Walking_on_snow_covered_gravel_06.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/hit2.ogg | Corsica_S-Walking_on_snow_covered_gravel_10.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hellrock/hit3.ogg | Corsica_S-Walking_on_snow_covered_gravel_14.flac | [42 Snow and Gravel Footsteps](https://opengameart.org/content/42-snow-and-gravel-footsteps) (qubodup (recorded by Corsica_S)) | CC0 1.0 |
| block/hell_brick/step1.ogg | Fantozzi-StoneL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/hell_brick/step2.ogg | Fantozzi-StoneR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/hell_brick/step3.ogg | Fantozzi-StoneR2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/hell_brick/step4.ogg | Fantozzi-StoneR3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/hell_brick/break1.ogg | bfh1_rock_breaking_01.ogg, bfh1_rock_hit_01.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/break2.ogg | bfh1_rock_breaking_02.ogg, bfh1_rock_hit_01.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/break3.ogg | bfh1_rock_breaking_03.ogg, bfh1_rock_hit_01.ogg | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/place1.ogg | bfh1_rock_hit_01.ogg, sfx100v2_stones_01.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/place2.ogg | bfh1_rock_hit_01.ogg, sfx100v2_stones_02.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/place3.ogg | bfh1_rock_hit_01.ogg, sfx100v2_stones_03.ogg + original thump | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/hell_brick/hit1.ogg | sfx100v2_stones_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/hell_brick/hit2.ogg | sfx100v2_stones_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/hell_brick/hit3.ogg | sfx100v2_stones_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/basalt/step1.ogg | Fantozzi-StoneL1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/step2.ogg | Fantozzi-StoneL2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/step3.ogg | Fantozzi-StoneL3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/step4.ogg | Fantozzi-StoneR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/break1.ogg | bfh1_rock_breaking_01.ogg, sfx100v2_stones_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/break2.ogg | bfh1_rock_breaking_02.ogg, sfx100v2_stones_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/break3.ogg | bfh1_rock_breaking_03.ogg, sfx100v2_stones_03.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/place1.ogg | bfh1_rock_falling_03.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/place2.ogg | bfh1_rock_falling_06.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/place3.ogg | bfh1_rock_falling_09.ogg + original thump | [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/basalt/hit1.ogg | Fantozzi-StoneR1.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/hit2.ogg | Fantozzi-StoneR2.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/basalt/hit3.ogg | Fantozzi-StoneR3.flac | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)) | CC0 1.0 |
| block/soul/step1.ogg | sand_footsteps_0.mp3 (from 0.17s), sfx100v2_air_01.ogg | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/step2.ogg | sand_footsteps_0.mp3 (from 1.41s), sfx100v2_air_02.ogg | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/step3.ogg | sand_footsteps_0.mp3 (from 4.41s), sfx100v2_air_03.ogg | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/step4.ogg | sand_footsteps_0.mp3 (from 0.80s), sfx100v2_air_01.ogg | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/break1.ogg | sand_footsteps_0.mp3 (from 2.00s), sfx100v2_air_02.ogg + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/break2.ogg | sand_footsteps_0.mp3 (from 3.22s), sfx100v2_air_03.ogg + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/break3.ogg | sand_footsteps_0.mp3 (from 5.05s), sfx100v2_air_01.ogg + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/soul/place1.ogg | sand_footsteps_0.mp3 (from 4.41s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/soul/place2.ogg | sand_footsteps_0.mp3 (from 0.80s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/soul/place3.ogg | sand_footsteps_0.mp3 (from 2.00s) + original thump | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/soul/hit1.ogg | sand_footsteps_0.mp3 (from 3.22s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/soul/hit2.ogg | sand_footsteps_0.mp3 (from 5.05s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/soul/hit3.ogg | sand_footsteps_0.mp3 (from 6.20s) | [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) (Peludo) | CC0 1.0 |
| block/hell_wart/step1.ogg | Fantozzi-SandL1.flac, slime_02.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/step2.ogg | Fantozzi-SandL2.flac, slime_06.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/step3.ogg | Fantozzi-SandL3.flac, slime_10.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/step4.ogg | Fantozzi-SandR1.flac, slime_14.ogg | [Fantozzi's Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) (qubodup (recorded by Fantozzi)); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/break1.ogg | slime_01.ogg, leaves01.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/break2.ogg | slime_07.ogg, leaves02.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/break3.ogg | slime_11.ogg, leaves01.ogg | [Different steps on wood, stone, leaves, gravel and mud](https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud) (TinyWorlds); [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/place1.ogg | slime_04.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/place2.ogg | slime_08.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/place3.ogg | slime_12.ogg + original thump | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/hit1.ogg | slime_03.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/hit2.ogg | slime_07.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/hell_wart/hit3.ogg | slime_15.ogg | [40 CC0 water / splash / slime SFX](https://opengameart.org/content/40-cc0-water-splash-slime-sfx) (rubberduck) | CC0 1.0 |
| block/lab_metal/step1.ogg | footstep02.ogg, sfx100v2_metal_01.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/step2.ogg | footstep03.ogg, sfx100v2_metal_02.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/step3.ogg | footstep07.ogg, sfx100v2_metal_03.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/step4.ogg | footstep00.ogg, sfx100v2_metal_04.ogg | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/break1.ogg | sfx100v2_metal_02.ogg, sfx100v2_switch_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/break2.ogg | sfx100v2_metal_04.ogg, sfx100v2_switch_02.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/break3.ogg | sfx100v2_metal_06.ogg, sfx100v2_switch_01.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/place1.ogg | metalClick.ogg, sfx100v2_metal_01.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/place2.ogg | metalLatch.ogg, sfx100v2_metal_03.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/place3.ogg | metalClick.ogg, sfx100v2_metal_05.ogg + original thump | [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/hit1.ogg | sfx100v2_metal_04.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/hit2.ogg | sfx100v2_metal_05.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_metal/hit3.ogg | sfx100v2_metal_06.ogg | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_tile/step1.ogg | footstep07.ogg, dishes_01.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/lab_tile/step2.ogg | footstep08.ogg, dishes_02.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/lab_tile/step3.ogg | footstep00.ogg, dishes_03.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/lab_tile/step4.ogg | footstep01.ogg, dishes_04.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) (Kenney (kenney.nl)) | CC0 1.0 |
| block/lab_tile/break1.ogg | dishes_01.ogg, sfx100v2_stones_01.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_tile/break2.ogg | dishes_02.ogg, sfx100v2_stones_02.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_tile/break3.ogg | dishes_03.ogg, sfx100v2_stones_03.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) (rubberduck) | CC0 1.0 |
| block/lab_tile/place1.ogg | dishes_02.ogg, bfh1_rock_hit_01.ogg + original thump | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/lab_tile/place2.ogg | dishes_03.ogg, bfh1_rock_hit_01.ogg + original thump | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/lab_tile/place3.ogg | dishes_04.ogg, bfh1_rock_hit_01.ogg + original thump | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck); [75 CC0 breaking / falling / hit sfx](https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx) (rubberduck) | CC0 1.0 |
| block/lab_tile/hit1.ogg | dishes_04.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck) | CC0 1.0 |
| block/lab_tile/hit2.ogg | dishes_03.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck) | CC0 1.0 |
| block/lab_tile/hit3.ogg | dishes_02.ogg | [100 CC0 SFX](https://opengameart.org/content/100-cc0-sfx) (rubberduck) | CC0 1.0 |

## Creature voices (1.20)

One Ogg sprite per creature sound set (every idle call, hurt, death, alert and extra of that creature, cut
apart at runtime by src/core/audio/CreatureSounds.js from the generated clip tables). Built by
`tools/gen-creature-sounds.py` from the recipes in `tools/creature-sounds/*.json` (the recipe "sources" keep
the page, author and licence of every recording; `tools/creature-sounds/fetch-freesound.py` downloads a
source only when its freesound page shows CC0 1.0). Real animals are real CC0 recordings, cut, gated and
filtered; the dinosaurs are designed from slowed and layered CC0 animal recordings plus synthesis; the
parasites, bosses and Hell creatures are original synthesis (the throat model of tools/gen-voice-sounds.py).
Mono, 22.05 kHz (32 kHz for high birdsong), Vorbis q1-2, active RMS -15 dBFS. No Mojang sounds.

| File | Made from | License |
|---|---|---|
| mob/farm/pig.ogg | [Pig - Grunt 1 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233169/) (JarredGibb); [Pig - Grunt 2 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233170/) (JarredGibb); [Pig - Grunt 3 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233171/) (JarredGibb); [Pig - Grunt and Squeal 3 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233176/) (JarredGibb); [Pig in slop squealing](https://freesound.org/people/mrmunk/sounds/344972/) (mrmunk); [Pig - Scream 2 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233152/) (JarredGibb) | CC0 1.0 |
| mob/farm/cow.ogg | [Cow - Moo 3 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233128/) (JarredGibb); [Cow - Moo 2 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233129/) (JarredGibb); [Cow - Moo 6 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233133/) (JarredGibb); [Cow - Moo 4 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233127/) (JarredGibb); [Cow - Moo 1 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233130/) (JarredGibb) | CC0 1.0 |
| mob/farm/sheep.ogg | [Sheep bleating](https://freesound.org/people/zachrau/sounds/362283/) (zachrau); [garden shears 01](https://freesound.org/people/_sinny_/sounds/822426/) (_sinny_) | CC0 1.0 |
| mob/farm/chicken.ogg | [Chicken clucking](https://freesound.org/people/Breviceps/sounds/456803/) (Breviceps); [Chicken Single Alarm Call](https://freesound.org/people/Rudmer_Rotteveel/sounds/316920/) (Rudmer_Rotteveel); [mouth pop6.wav](https://freesound.org/people/Reitanna/sounds/323742/) (Reitanna) | CC0 1.0 |
| mob/outbreak/runner.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/crawler.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/screamer.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/bloater.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/spitter.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/tank.ogg | original synthesis (throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/rotter.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/ripper.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/tick.ogg | original synthesis (burst, silence, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/hollow.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/lurker.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/mutant_giant.ogg | original synthesis (throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/frostbite.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/plague_heart.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/sergeant.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/shackled.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/matron.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/conjoined.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/cinder_husk.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/ember_wraith.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/wailer.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/magma_lump.ogg | original synthesis (burst, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/charred_knight.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/blight_hog.ogg | original synthesis (throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/shrieker.ogg | original synthesis (throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/molten_brute.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/ash_crawler.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/pyre_bloat.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/outbreak/fog_stalker.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/outbreak/pyre_shepherd.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/core/risen.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/dino/tyrannosaurus.ogg | [Elephant sound](https://freesound.org/people/ikbenraar/sounds/819668/) (ikbenraar); [Lion.wav](https://freesound.org/people/GJ55GB/sounds/488348/) (GJ55GB); [Lion roaring.mp3](https://freesound.org/people/Bidone/sounds/69572/) (Bidone); [Tiger Roar](https://freesound.org/people/lauramellis/sounds/263115/) (lauramellis); [Elephant Trumpets Growls.flac](https://freesound.org/people/D.jones/sounds/527845/) (D.jones) + original synthesis (burst, throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/ceratosaurus.ogg | [Dromedaries mooing](https://freesound.org/people/schots/sounds/693564/) (schots); [Alligator Growls 02.wav](https://freesound.org/people/D.jones/sounds/527844/) (D.jones); [S035_Camels_Mono.wav](https://freesound.org/people/P%C3%B3l/sounds/385912/) (Pól); [Crocodile scream (Amazonian Rainforest)](https://freesound.org/people/felix.blume/sounds/403373/) (felix.blume) + original synthesis (burst, throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/spinosaurus.ogg | [Sea Lion screaming in Caleta Portales (Chile)](https://freesound.org/people/felix.blume/sounds/499564/) (felix.blume); [Alligator Growls 02.wav](https://freesound.org/people/D.jones/sounds/527844/) (D.jones); [Lion roaring.mp3](https://freesound.org/people/Bidone/sounds/69572/) (Bidone); [Sea lions screaming on a rock in the Pacific Ocean (Chile)](https://freesound.org/people/felix.blume/sounds/146750/) (felix.blume); [Lobo Marino Grunendo - Growling Sea Lion](https://freesound.org/people/Diim_1/sounds/849186/) (Diim_1); [Crocodile scream (Amazonian Rainforest)](https://freesound.org/people/felix.blume/sounds/403373/) (felix.blume) + original synthesis (burst, throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/hatzegopteryx.ogg | [Heron](https://freesound.org/people/Aenimamusica/sounds/834209/) (Aenimamusica) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/quetzalcoatlus.ogg | [Crane bird calling.wav](https://freesound.org/people/joakgust/sounds/548491/) (joakgust); [Sand Hill Cranes.wav](https://freesound.org/people/EELLC/sounds/263615/) (EELLC) | CC0 1.0 |
| mob/dino/allosaurus.ogg | [Lion.wav](https://freesound.org/people/GJ55GB/sounds/488348/) (GJ55GB); [Angry tiger.wav](https://freesound.org/people/schots/sounds/439280/) (schots); [lion_growls.wav](https://freesound.org/people/stratcat322/sounds/270383/) (stratcat322); [Lion roaring.mp3](https://freesound.org/people/Bidone/sounds/69572/) (Bidone) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/carnotaurus.ogg | [Sea lions screaming on a rock in the Pacific Ocean (Chile)](https://freesound.org/people/felix.blume/sounds/146750/) (felix.blume); [S035_Camels_Mono.wav](https://freesound.org/people/P%C3%B3l/sounds/385912/) (Pól); [Sea Lion screaming in Caleta Portales (Chile)](https://freesound.org/people/felix.blume/sounds/499564/) (felix.blume); [Lobo Marino Grunendo - Growling Sea Lion](https://freesound.org/people/Diim_1/sounds/849186/) (Diim_1) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/utahraptor.ogg | [Ratites - Greater Rhea, Medium Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/861145/) (TheKingOfGeeks360); [Crocodile scream (Amazonian Rainforest)](https://freesound.org/people/felix.blume/sounds/403373/) (felix.blume); [goose honk](https://freesound.org/people/jahjahjahjah/sounds/805297/) (jahjahjahjah) + original synthesis (burst, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/triceratops.ogg | [Elephant sound](https://freesound.org/people/ikbenraar/sounds/819668/) (ikbenraar); [horse snort.wav](https://freesound.org/people/bruno.auzet/sounds/538697/) (bruno.auzet) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/stegosaurus.ogg | [S035_Camels_Mono.wav](https://freesound.org/people/P%C3%B3l/sounds/385912/) (Pól); [Dromedaries mooing](https://freesound.org/people/schots/sounds/693564/) (schots); [horse snort.wav](https://freesound.org/people/bruno.auzet/sounds/538697/) (bruno.auzet) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/ankylosaurus.ogg | [200427 Canada Goose honks single fly by, roof TORONTO 11am.wav](https://freesound.org/people/TRP/sounds/567035/) (TRP); [Ratites - Emu; Rumble, Take 2](https://freesound.org/people/TheKingOfGeeks360/sounds/861137/) (TheKingOfGeeks360); [goose honk](https://freesound.org/people/jahjahjahjah/sounds/805297/) (jahjahjahjah); [horse snort.wav](https://freesound.org/people/bruno.auzet/sounds/538697/) (bruno.auzet) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/pachycephalosaurus.ogg | [Ratites - Cassowary; Grunts](https://freesound.org/people/TheKingOfGeeks360/sounds/867853/) (TheKingOfGeeks360); [Ratites - Emu; Rumble, Take 2](https://freesound.org/people/TheKingOfGeeks360/sounds/861137/) (TheKingOfGeeks360); [Ratites - Ostrich; Snort, Close Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/867550/) (TheKingOfGeeks360) | CC0 1.0 |
| mob/dino/baryonyx.ogg | [Green frog, croaking.wav](https://freesound.org/people/SpliceSound/sounds/188195/) (SpliceSound); [Alligator Growls 02.wav](https://freesound.org/people/D.jones/sounds/527844/) (D.jones); [Crocodile scream (Amazonian Rainforest)](https://freesound.org/people/felix.blume/sounds/403373/) (felix.blume) + original synthesis (burst, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/dilophosaurus.ogg | [Ratites - Greater Rhea, Medium Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/861145/) (TheKingOfGeeks360); [CaneToad2.wav](https://freesound.org/people/bhobby/sounds/412096/) (bhobby); [Toads screaming at night in a moat behind a castle in Belgium](https://freesound.org/people/felix.blume/sounds/260205/) (felix.blume) + original synthesis (burst, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/parasaurolophus.ogg | [Sand Hill Cranes.wav](https://freesound.org/people/EELLC/sounds/263615/) (EELLC); [Crane bird calling.wav](https://freesound.org/people/joakgust/sounds/548491/) (joakgust) + original synthesis (throat, tone, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/therizinosaurus.ogg | [Ratites - Emu; Rumble, Take 2](https://freesound.org/people/TheKingOfGeeks360/sounds/861137/) (TheKingOfGeeks360); [Elephant sound](https://freesound.org/people/ikbenraar/sounds/819668/) (ikbenraar); [Ratites - Ostrich; Snort, Close Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/867550/) (TheKingOfGeeks360) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/brachiosaurus.ogg | [Elephant sound](https://freesound.org/people/ikbenraar/sounds/819668/) (ikbenraar); [Elephant Trumpets Growls.flac](https://freesound.org/people/D.jones/sounds/527845/) (D.jones) + original synthesis (throat, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/dino/compsognathus.ogg | [Crocodile scream (Amazonian Rainforest)](https://freesound.org/people/felix.blume/sounds/403373/) (felix.blume); [goose honk](https://freesound.org/people/jahjahjahjah/sounds/805297/) (jahjahjahjah) | CC0 1.0 |
| mob/dino/microraptor.ogg | [Cranes - East African Crowned Crane; Duet, Closed- and Open-billed Calls, Other Birds in Background, Close Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/879959/) (TheKingOfGeeks360) | CC0 1.0 |
| mob/dino/hive_mite.ogg | [Cicadas ](https://freesound.org/people/dethrok/sounds/272169/) (dethrok); [Gel Squelches.wav](https://freesound.org/people/mincedbeats/sounds/593990/) (mincedbeats); [squelching.mp3](https://freesound.org/people/tiddles451/sounds/547446/) (tiddles451) | CC0 1.0 |
| mob/wild/deer.ogg | [Deer Meewing 01.wav](https://freesound.org/people/msantoro11/sounds/351113/) (msantoro11) | CC0 1.0 |
| mob/wild/boar.ogg | [Wild boars](https://freesound.org/people/felix.blume/sounds/612995/) (felix.blume) | CC0 1.0 |
| mob/wild/snow_leopard.ogg | [Lion lament](https://freesound.org/people/roman_cgr/sounds/223978/) (roman_cgr); [Wild Cats - Siberian Lynx, Huff](https://freesound.org/people/TheKingOfGeeks360/sounds/844316/) (TheKingOfGeeks360) | CC0 1.0 |
| mob/wild/raccoon.ogg | [racoon gecker.wav](https://freesound.org/people/h_sylvan/sounds/637445/) (h_sylvan); [120827 Raccoon, bark, screech, yelp, squeal, backyard, Toronto.wav](https://freesound.org/people/TRP/sounds/616622/) (TRP) | CC0 1.0 |
| mob/wild/skunk.ogg | [river otter or weasel 2006-09-17.mp3](https://freesound.org/people/stackpool/sounds/23142/) (stackpool) | CC0 1.0 |
| mob/wild/squirrel.ogg | [Red_Squirrel_chatter.wav](https://freesound.org/people/philberts/sounds/111393/) (philberts); [Rodents - Eastern Gray Squirrel; Chatter, Close Perspective](https://freesound.org/people/TheKingOfGeeks360/sounds/852386/) (TheKingOfGeeks360) | CC0 1.0 |
| mob/wild/hedgehog.ogg | [Various hedgehog sounds](https://freesound.org/people/fthgurdy/sounds/528187/) (fthgurdy); [Angry hedgehog huffing snorting 2](https://freesound.org/people/fthgurdy/sounds/528178/) (fthgurdy) | CC0 1.0 |
| mob/wild/seal.ogg | [Aquarium - Seal Vocalizations](https://freesound.org/people/RavenWolfProds/sounds/503682/) (RavenWolfProds) | CC0 1.0 |
| mob/wild/orca.ogg | [Dolphin screaming underwater in Caribbean Sea (Mexico)](https://freesound.org/people/felix.blume/sounds/161691/) (felix.blume); [ORCA.wav](https://freesound.org/people/mikewest/sounds/198937/) (mikewest) | CC0 1.0 |
| mob/wild/lobster.ogg | [200612 Lobsters, breathing, clicking, watery, almost electrical 5pm.flac](https://freesound.org/people/TRP/sounds/567727/) (TRP); [Lobster Breathing](https://freesound.org/people/baryy/sounds/486749/) (baryy); [Step on a slug (Splat!) 2](https://freesound.org/people/Breviceps/sounds/447930/) (Breviceps); [Step on a slug (Splat!) 1](https://freesound.org/people/Breviceps/sounds/447929/) (Breviceps) | CC0 1.0 |
| mob/wild/snake.ogg | [snarling Snake](https://freesound.org/people/florianreichelt/sounds/423454/) (florianreichelt) | CC0 1.0 |
| mob/wild/lizard.ogg | [ThằngLằng.wav](https://freesound.org/people/SieuAmThanh/sounds/400573/) (SieuAmThanh) | CC0 1.0 |
| mob/wild/snail.ogg | [squelching.mp3](https://freesound.org/people/tiddles451/sounds/547446/) (tiddles451); [Step on a slug (Splat!) 2](https://freesound.org/people/Breviceps/sounds/447930/) (Breviceps) | CC0 1.0 |
| mob/wild/fish.ogg | [Fish Splashing Release 1.wav](https://freesound.org/people/paulprit/sounds/507094/) (paulprit); [FishFlappingTail.wav](https://freesound.org/people/ramattahatta/sounds/649003/) (ramattahatta) | CC0 1.0 |
| mob/wild/insect.ogg | [Insect Superfast Wing Flap](https://freesound.org/people/kalhan/sounds/482733/) (kalhan) | CC0 1.0 |
| mob/wild/eagle.ogg | [red-tailed-hawk.wav](https://freesound.org/people/1888software/sounds/575524/) (1888software) | CC0 1.0 |
| mob/wild/crow.ogg | [crow.wav](https://freesound.org/people/nigelcoop/sounds/75162/) (nigelcoop); [Hooded Crow: Cawing](https://freesound.org/people/Mish7913/sounds/741366/) (Mish7913); [Crow Caw](https://freesound.org/people/qubodup/sounds/813115/) (qubodup) | CC0 1.0 |
| mob/wild/blue_jay.ogg | [210913 Blue Jay, calls many, close, urban backyard, TORONTO 9am.wav](https://freesound.org/people/TRP/sounds/616988/) (TRP) | CC0 1.0 |
| mob/wild/owl.ogg | [Owl Hoot](https://freesound.org/people/Breviceps/sounds/465697/) (Breviceps) | CC0 1.0 |
| mob/wild/songbird.ogg | [House Finch extended songs 77mel A 190404.flac](https://freesound.org/people/TRP/sounds/574281/) (TRP) | CC0 1.0 |
| mob/wild/turkey.ogg | [Turkey - Gobble - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233123/) (JarredGibb); [Turkey - Gobble 5 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233120/) (JarredGibb); [Turkey - Gobble 6 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233121/) (JarredGibb); [Turkey - Gobble 2 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233124/) (JarredGibb); [Turkey - Gobble 3 - 96kHz.wav](https://freesound.org/people/JarredGibb/sounds/233125/) (JarredGibb); [mouth pop6.wav](https://freesound.org/people/Reitanna/sounds/323742/) (Reitanna) | CC0 1.0 |
| mob/wild/duck.ogg | [Duck_quack_2_Sweden.wav](https://freesound.org/people/calodas/sounds/188375/) (calodas); [mouth pop6.wav](https://freesound.org/people/Reitanna/sounds/323742/) (Reitanna) | CC0 1.0 |
| mob/wild/dog.ogg | [Frustrated Canine Barking](https://freesound.org/people/qubodup/sounds/826927/) (qubodup); [Short Dog Bark](https://freesound.org/people/qubodup/sounds/827323/) (qubodup); [Dog Long Greeting Yelp](https://freesound.org/people/qubodup/sounds/827539/) (qubodup); [Dog Angry Snarling](https://freesound.org/people/DaniloSFX/sounds/672732/) (DaniloSFX) | CC0 1.0 |
| mob/wild/wolf.ogg | [Cooper Creek 20160313_014852 solitary wolf howl very clear.wav](https://freesound.org/people/betchkal/sounds/500646/) (betchkal); [Husky dog barking and "talking"](https://freesound.org/people/exe2be/sounds/535458/) (exe2be); [Dog snarl.mp3](https://freesound.org/people/strongbot/sounds/341090/) (strongbot) + original synthesis (silence, tools/gen-creature-sounds.py) | CC0 1.0 + original |
| mob/wild/bear.ogg | [Bear Angry Growl](https://freesound.org/people/celldroid/sounds/763026/) (celldroid); [Lion lament](https://freesound.org/people/roman_cgr/sounds/223978/) (roman_cgr) | CC0 1.0 |
| mob/wild/bison.ogg | [Bison bellowing - Yellowstone National Park](https://freesound.org/people/Nivatius/sounds/519594/) (Nivatius); [Bison](https://freesound.org/people/timpet55/sounds/873888/) (timpet55) | CC0 1.0 |
| mob/afterglow/blistered.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/shining_blistered.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/ashhound.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/leech_tick.ogg | original synthesis (burst, silence, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/lamp_moth.ogg | original synthesis (burst, silence, tools/gen-creature-sounds.py) | original |
| mob/afterglow/tumorback.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/afterglow/rat.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/husk.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/afterglow/ash_roach.ogg | original synthesis (burst, silence, tools/gen-creature-sounds.py) | original |
| mob/afterglow/glass_crawler.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/shiverer.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/icebound.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/rime_wolf.ogg | original synthesis (burst, throat, tools/gen-creature-sounds.py) | original |
| mob/iceage/pale_owl.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/woolback.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/snow_hare.ogg | original synthesis (burst, tone, tools/gen-creature-sounds.py) | original |
| mob/iceage/snuffer.ogg | original synthesis (burst, throat, tone, tools/gen-creature-sounds.py) | original |
| item/fm_horn1.ogg, item/fm_pipe1.ogg | original synthesis (tools/gen-fm-gear-sounds.py) | original |
| mob/floodmark/drenched.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/limpet.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/eel.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/gull.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/crab.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/caller.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/floodmark/pilot.ogg | original synthesis (tools/creature-sounds/design-floodmark.py) | original |
| mob/trickortreat/strawman.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/huskling.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/gleaner.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/gourd.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/crow.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/ram.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/bellwether.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/trickortreat/reeve.ogg | original synthesis (tools/creature-sounds/design-trickortreat.py) | original |
| mob/deepindebt/watcher.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/grabber.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/netted.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/gull.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/heavy.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/collector.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/talker.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/deepindebt/mother.ogg | original synthesis (tools/creature-sounds/design-deepindebt.py) | original |
| mob/cavein/blind.ogg | original synthesis (tools/creature-sounds/design-cavein.py) | original |
| mob/cavein/miner.ogg | original synthesis (tools/creature-sounds/design-cavein.py) | original |
| mob/cavein/eel.ogg | original synthesis (tools/creature-sounds/design-cavein.py) | original |
| mob/cavein/grub.ogg | original synthesis (tools/creature-sounds/design-cavein.py) | original |
| mob/cavein/digger.ogg | original synthesis (tools/creature-sounds/design-cavein.py) | original |
| mob/silentnight/oldman.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/singer.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/snowman.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/caller.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/nutcracker.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/reindeer.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/neighbour.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/silentnight/robin.ogg | original synthesis (tools/creature-sounds/design-silentnight.py) | original |
| mob/getwellsoon/surgeon.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/nurse.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/porter.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/gasman.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/screamer.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/sleeper.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/getwellsoon/patient.ogg | original synthesis (tools/creature-sounds/design-getwellsoon.py) | original |
| mob/mindthegap/passenger.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/dodger.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/inspector.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/follower.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/cleaner.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/walker.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/bag.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/swimmer.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/waiting.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/counter.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/neighbour.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/driver.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/mindthegap/busker.ogg | original synthesis (tools/creature-sounds/design-mindthegap.py) | original |
| mob/closingtime/dummy.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/greeter.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/dresser.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/shoplifter.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/polisher.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/windup.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/audience.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/ballpit.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/watchman.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/closingtime/loader.ogg | original synthesis (tools/creature-sounds/design-closingtime.py) | original |
| mob/outofyourdepth/knocker.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/lamp.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/long.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/suit.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/floor.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/wyn.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/gulper.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/jelly.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/outofyourdepth/crab.ogg | original synthesis (tools/creature-sounds/design-outofyourdepth.py) | original |
| mob/lastperiod/lunch.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/coach.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/librarian.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/caretaker.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/chemist.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/music.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/substitute.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/principal.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/paper.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/driver.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/lastperiod/passenger.ogg | original synthesis (tools/creature-sounds/design-lastperiod.py) | original |
| mob/breakout/scp173.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp096.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp049.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp049_2.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp106.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp682.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp939.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp966.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp457.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/sick_low.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/sick_high.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp1048.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp1048a.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp1048c.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp999.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/breakout/scp131.ogg | original synthesis (tools/creature-sounds/design-breakout.py) | original, CC BY-SA 3.0 |
| mob/heatwave/digger.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/long.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/waver.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/dried.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/scorpion.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/vulture.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/camel.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/hare.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/lizard.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/heatwave/fox.ogg | original synthesis (tools/creature-sounds/design-heatwave.py) | original |
| mob/sametimetomorrow/age2.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/age3.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/age4.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/age5.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/postman.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/lamplighter.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/sametimetomorrow/landlady.ogg | original synthesis (tools/creature-sounds/design-sametimetomorrow.py) | original |
| mob/goingup/porter.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/guest.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/doorman.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/dark.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/above.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/wall.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/caller.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/pair_a.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/pair_b.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/usher.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/bather.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
| mob/goingup/concierge.ogg | original synthesis (tools/creature-sounds/design-goingup.py) | original |
