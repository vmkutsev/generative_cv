# Генеративные модели компьютерного зрения · ДЗ 2

| Файл | Содержимое |
| --- | --- |
| [part_2_1/HW_2_1_diffusion_SR.ipynb](part_2_1/HW_2_1_diffusion_SR.ipynb) | Выполненный шаблон с Conditional DDPM, NCSN и Rectified Flow на Tiny ImageNet. |
| [part_2_1/checkpoints/](part_2_1/checkpoints/) | Финальные `state_dict` трёх моделей. |
| [part_2_1/tensorboard/](part_2_1/tensorboard/) | Loss и итоговые метрики по каждой модели. |
| [part_2_2/HW_2_2_DIV2K_SR.ipynb](part_2_2/HW_2_2_DIV2K_SR.ipynb) | Сравнение готовых моделей и ансамблей на DIV2K train и финальная оценка на 100 validation-парах. |
| [part_2_2/REPORT.md](part_2_2/REPORT.md) | Источники весов, абляция, итоговые метрики и условия запуска. |
| [HAT_SRx4_ImageNet-pretrain.pth](part_2_2/checkpoints/HAT_SRx4_ImageNet-pretrain.pth) | Авторские веса выбранной HAT ×4. [Лицензия оригинала](part_2_2/checkpoints/LICENSE-HAT.txt). |
| [part_2_2/tensorboard/](part_2_2/tensorboard/) | Метрики сравнения и финальной оценки. |
| [part_2_2/comparison.png](part_2_2/comparison.png) | Кропы Bicubic, RLFN, выбранной модели и HR. |

Запуски выполнены на NVIDIA A100 с PyTorch 2.6.0 и torchvision 0.21.0. В обоих запусках задан seed 2026. Для 2.1 фиксированные ячейки использовали пять эпох для каждой модели и 128 validation-изображений для итоговой таблицы. Оператор деградации в этих ячейках — `torchvision.transforms.functional.resize` с интерполяцией bilinear по умолчанию.

Для запуска 2.1 нужны `diffusers==0.33.1`, `lpips==0.1.4`, `scikit-image==0.25.2`, `pandas==2.2.3`, `matplotlib==3.10.3` и `tqdm==4.67.1`. Путь к кэшу Tiny ImageNet задаётся переменной `TINY_IMAGENET_ROOT`. Можно указать `TINY_IMAGENET_URL=https://cs231n.stanford.edu/tiny-imagenet-200.zip` или положить проверенный архив `tiny-imagenet-200.zip` рядом с каталогом датасета.

Для запуска 2.2 нужны `pyiqa==0.1.14.1`, `spandrel==0.4.2`, `scikit-image==0.25.2`, `pandas==2.2.3` и `matplotlib==3.10.3`. В окружении без GUI установите `opencv-python-headless==4.12.0.88` после установки pyiqa, чтобы она предоставляла модуль `cv2`. Ноутбук скачивает официальные архивы DIV2K в `div2k-val/` и недостающие веса в `checkpoints/`; запускать его удобно из каталога `part_2_2/`.
