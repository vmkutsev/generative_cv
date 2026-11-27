# Генеративные модели компьютерного зрения · ДЗ 1

Ноутбуки содержат выполненные ячейки, графики и объяснения. Чекпоинты сохранены как PyTorch `state_dict`.

| Файл | Содержимое |
| --- | --- |
| [part_A/HW_1_part_A.ipynb](part_A/HW_1_part_A.ipynb) | VAE: обучение, реконструкции и редактирование улыбки. |
| [part_A/checkpoints/vae_final.pth](part_A/checkpoints/vae_final.pth) | Финальные веса VAE. |
| [part_A/tensorboard/](part_A/tensorboard/) | Логи обучения VAE и визуализаций. |
| [part_B/HW_1_part_B.ipynb](part_B/HW_1_part_B.ipynb) | StyleGAN-подобная модель: обучение, генерация, интерполяция, смешивание стилей и FID. |
| [part_B/checkpoints/stylegan_G_final.pth](part_B/checkpoints/stylegan_G_final.pth) | Финальные веса EMA-генератора, использованного для изображений и FID. |
| [part_B/checkpoints/stylegan_D_final.pth](part_B/checkpoints/stylegan_D_final.pth) | Финальные веса дискриминатора. |
| [part_B/tensorboard/](part_B/tensorboard/) | Логи обучения GAN и оценки FID. |
| [part_B/images/generated_gallery.png](part_B/images/generated_gallery.png) | Галерея из 64 сгенерированных лиц. |
| [part_B/images/interpolation.png](part_B/images/interpolation.png) | Интерполяция между двумя латентными кодами. |
| [part_B/images/style_mixing.png](part_B/images/style_mixing.png) | Смешивание стилей при разных границах переключения. |
