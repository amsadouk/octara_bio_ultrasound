# Note de calcul - nouvelles sondes du coffret

*Generee par `calc/calc_sondes.py`. Memes materiaux et memes hypotheses que la note principale. Calculs analytiques : pas de simulation de champ ni de mesure.*

## Sonde cardiaque (phased array)

| Grandeur | Valeur |
|---|---|
| f0_MHz | 2.7 |
| band_MHz | [1.6, 3.8] |
| n_elements | 64 |
| pitch_mm | 0.28 |
| kerf_mm | 0.03 |
| elevation_mm | 13.0 |
| lambda_mm | 0.57 |
| pitch_over_lambda | 0.49 |
| pzt_t_mm | 0.593 |
| ml_t_mm | 0.245 |
| elev_focus_mm | 70.0 |
| lens_R_mm | 37.8 |
| lens_half_width_mm | 7.6 |
| lens_sag_mm | 0.772 |
| lens_min_t_mm | 0.4 |
| lens_loss_dB | 1.6 |
| penetration_mm | 213.0 |
| axial_res_mm | 0.59 |
| aperture_mm | 17.92 |
| steer_deg | 45 |
| pitch_max_mm | 0.334 |
| lateral_res_100mm | 3.2 |
| depth_mm | 160 |
| fps_128_lines | 34.0 |
| fps_128_lines_4mla | 137.0 |
| footprint_mm | [25.6, 18.8] |
| doppler_pw_vmax_100mm | 0.95 |
| grating_ok | True |

## Sonde endocavitaire

| Grandeur | Valeur |
|---|---|
| f0_MHz | 6.5 |
| band_MHz | [3.7, 9.3] |
| n_elements | 128 |
| pitch_mm | 0.2045 |
| kerf_mm | 0.025 |
| elevation_mm | 6.0 |
| lambda_mm | 0.237 |
| pitch_over_lambda | 0.86 |
| pzt_t_mm | 0.246 |
| ml_t_mm | 0.102 |
| elev_focus_mm | 25.0 |
| lens_R_mm | 13.5 |
| lens_half_width_mm | 4.2 |
| lens_sag_mm | 0.67 |
| lens_min_t_mm | 0.35 |
| lens_loss_dB | 3.3 |
| penetration_mm | 86.0 |
| axial_res_mm | 0.25 |
| radius_mm | 10.0 |
| fov_deg | 150.0 |
| active_chord_mm | 11.5 |
| lateral_res_40mm | 0.83 |
| depth_mm | 80 |
| fps_128_lines | 63.0 |
| shaft_mm | [21.0, 20.0] |
| shaft_length_mm | 150 |
| T_max_C | 43.0 |
| T_cut_C | 41.0 |
| grating_lobe_deg_at_20deg | 55.0 |

## Sonde 3D/4D motorisee

| Grandeur | Valeur |
|---|---|
| f0_MHz | 3.5 |
| band_MHz | [2.0, 5.0] |
| n_elements | 128 |
| pitch_mm | 0.3 |
| kerf_mm | 0.03 |
| elevation_mm | 13.0 |
| radius_mm | 40.0 |
| pzt_t_mm | 0.46 |
| lens_R_mm | 32.4 |
| elev_focus_mm | 60.0 |
| sweep_deg | 35.0 |
| planes | 40 |
| depth_mm | 140 |
| volume_time_s | 0.258 |
| volumes_per_s | 3.9 |
| sweep_Hz | 1.94 |
| plane_step_deg | 1.79 |
| moving_mass_g | 27.8 |
| inertia_kgm2 | 7.4e-06 |
| torque_array_mNm | 2.03 |
| belt | {'type': 'MXL', 'pitch_mm': 2.032, 'motor_teeth': 12, 'cradle_teeth': 36, 'belt_teeth': 44, 'ratio': 3.0, 'centre_distance_mm': 18.683, 'width_mm': 3.2} |
| torque_motor_mNm | 0.75 |
| motor | FAULHABER AM1524 (6 mNm maintien, 24 pas/tr) |
| motor_torque_available_mNm | 3.0 |
| motor_steps_per_s | 85.0 |
| microstep_16_deg | 0.312 |
| axis_to_lens_mm | 26.0 |
| torque_margin | 4.0 |

## Crayon Doppler continu

| Grandeur | Valeur |
|---|---|
| f0_MHz | 2.0 |
| crystals | 2 demi-disques PZT (emission / reception) |
| disc_mm | 12.0 |
| barrier_mm | 0.5 |
| lambda_mm | 0.77 |
| pzt_t_mm | 1.14 |
| ml_t_mm | 0.331 |
| tilt_deg | 2.61 |
| crossing_depth_mm | 60.0 |
| near_field_mm | 22.0 |
| vmax_design_m_s | 7.0 |
| doppler_shift_kHz_at_vmax | 18.2 |
| connection | 2 x LEMO 00.250 (50 ohm) sur la sonde cardiaque ; melangeur CW de l'AFE5832LP |
