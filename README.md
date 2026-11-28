// 1. Справочник марок физических кабелей связи (пример структуры)
const CABLES = [
];

// 2. Модель состояния: узлы (ШК, РК, ККС) и многоуровневые линии (магистраль / отводы)
const state = {
  mapMode: 'view', // 'view' | 'route' | 'add_ats' | 'add_node' | 'add_rk'
  routes: [
    {
      id: 'r1',
      name: 'Магистраль 1',
      role: 'trunk',        // 'trunk' (#DC2626) | 'branch_trunk' (#2563EB) | 'branch_sub' (#16A34A)
      cableId: 'tzg_52x4_09',
      cableNum: 'К-101',
      fromShk: 'ШК-1',
      toShk: 'ШК-3',
      ringInfo: 'Окольцован через ШК-2',
      points: [
        // { lat, lng, label, street, nodeId, fitting: 'muff'|'glove'|'none', wellNum, wellBlock, wellDesc }
      ]
    }
  ],
  nodes: [
    // ШК-* (с боксами, загрузкой и повреждениями в нФ/м), РК (до 20 номеров и организацией), ККС (колодцы)
  ]
};

// 3. Интерфейс расчёта электрических параметров линии
function computeMetrics() {
  // Расчёт длины по гаверсинусам с учётом способа прокладки (коэфф. запаса)
  // Суммирование сопротивления шлейфа (2 * R_жилы * L + R_перех на муфтах и перчатках)
  // Расчёт рабочего затухания на выбранной частоте (0.8–1024 кГц) и ёмкости (нФ)
  // ... внутренняя логика расчёта и агрегации по участкам скрыта
}

// 4. Каркас быстрого Canvas-слоя для локальных офлайн-карт (.geojson)
const FastVectorMapLayer = L.Layer.extend({
  initialize: function (layers) {
    this._roads = layers.roads || [];
    this._buildings = layers.buildings || [];
    this._areas = layers.areas || [];
  },
  _draw: function (ctx, size) {
    // Отсечение объектов по текущему экрану (viewport culling),
    // отрисовка цветных слоёв, зданий, номеров домов (z17+) и 2D-проверка коллизий подписей
    // ... реализация рендера и Web Worker парсера скрыта
  }
});# -
Программа для расчетов стоимости прокладки кабельных линий
