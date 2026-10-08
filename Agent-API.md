# API

## app.py
- `SimpleNet.__init__` (method) [`app.py:24`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py#L24) `def __init__(self)`
- `SimpleNet.forward` (method) [`app.py:30`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py#L30) `def forward(self, x)`
- `SimpleNet.simulate_training` (method) [`app.py:35`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py#L35) `def simulate_training(epochs, lr, dataset_size)` -- Simula entrenamiento con detección de overfitting real
- `SimpleNet.create_plot` (method) [`app.py:97`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py#L97) `def create_plot(L_values, regimes)` -- Crea gráfico de la evolución de L
- `SimpleNet.export_report` (method) [`app.py:141`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py#L141) `def export_report(history, model_name)` -- Exporta reporte en formato JSON

## experiments/01_ultra_fast.py
- `ModeloMNISTPequeno.__init__` (method) [`experiments/01_ultra_fast.py:21`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/01_ultra_fast.py#L21) `def __init__(self)`
- `ModeloMNISTPequeno.forward` (method) [`experiments/01_ultra_fast.py:30`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/01_ultra_fast.py#L30) `def forward(self, x)`
- `ModeloMNISTPequeno.run` (method) [`experiments/01_ultra_fast.py:38`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/01_ultra_fast.py#L38) `def run()`

## experiments/02_complete_mnist.py
- `CNNMNIST.__init__` (method) [`experiments/02_complete_mnist.py:20`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/02_complete_mnist.py#L20) `def __init__(self)`
- `CNNMNIST.forward` (method) [`experiments/02_complete_mnist.py:30`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/02_complete_mnist.py#L30) `def forward(self, x)`
- `CNNMNIST.run` (method) [`experiments/02_complete_mnist.py:40`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/02_complete_mnist.py#L40) `def run()`

## experiments/03_forced_collapse.py
- `setup_matplotlib` (function) [`experiments/03_forced_collapse.py:15`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L15) `def setup_matplotlib()` -- Configuración de matplotlib consolidada de los 3 experimentos Maneja diferentes backends y fuentes internacionales
- `plot_training_dynamics` (function) [`experiments/03_forced_collapse.py:39`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L39) `def plot_training_dynamics(history, loss_train, loss_val, save_path, show_layers, dpi)` -- Gráficos comprehensivos consolidados de los 3 experimentos Reproduce el análisis completo: L, pérdida, capas...
- `validate_early_stopping` (function) [`experiments/03_forced_collapse.py:196`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L196) `def validate_early_stopping(history, loss_val, threshold_L, threshold_loss_increase)` -- Valida retroactivamente si L predijo el colapso antes que val_loss Reproduce el análisis de "2-3 épocas de...
- `export_report` (function) [`experiments/03_forced_collapse.py:312`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L312) `def export_report(history, model_name, save_path, include_layers)` -- Exporta reporte JSON comprehensivo para integración con pipelines Consolidado de los 3 experimentos
- `detect_collapse_epoch` (function) [`experiments/03_forced_collapse.py:420`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L420) `def detect_collapse_epoch(history, threshold)` -- Detecta la primera época donde se observó colapso (L < threshold)
- `calculate_trend` (function) [`experiments/03_forced_collapse.py:432`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L432) `def calculate_trend(history, window)` -- Calcula la tendencia de L en las últimas `window` épocas
- `summary_table` (function) [`experiments/03_forced_collapse.py:457`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/experiments/03_forced_collapse.py#L457) `def summary_table(history, loss_train, loss_val, n_epochs)` -- Genera tabla resumen en formato texto para consola Consolida las tablas de los 3 experimentos
