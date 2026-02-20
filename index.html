import React, { useState } from 'react';
import { Eye, Ruler, Calculator, Copy, Check, ChevronRight, Sparkles, Printer, HelpCircle, Moon, Sun } from 'lucide-react';

export default function SGXProSystem() {
  const [step, setStep] = useState(1);
  const [copiedField, setCopiedField] = useState(null);
  const [hoveredTooltip, setHoveredTooltip] = useState(null);
  const [darkMode, setDarkMode] = useState(false);

  const [receta, setReceta] = useState({
    OD: { esf: '', cil: '', eje: '', add: '', dp: '' },
    OI: { esf: '', cil: '', eje: '', add: '', dp: '' },
    material: 'CR39'
  });

  const [bloque, setBloque] = useState({
    frontCurve: '',
    backCurve: '',
    diameter: '',
    centerThickness: '',
    edgeThickness: ''
  });

  const POLISHING_ALLOWANCE = 0.25;

  const getIndex = (material) => {
    const indices = { 'CR39': 1.498, '1.56': 1.560, '1.67': 1.665 };
    return indices[material] || 1.498;
  };

  const dioptersToRadius = (diopters, index) => {
    if (diopters === 0) return Infinity;
    return ((index - 1) * 1000) / diopters;
  };

  const calcularSag = (curve, diameter, index) => {
    if (!curve || !diameter) return 0;
    const radius = dioptersToRadius(parseFloat(curve), parseFloat(index));
    if (radius === Infinity) return 0;
    const y = parseFloat(diameter) / 2;
    const sag = radius - Math.sqrt(radius * radius - y * y);
    return isNaN(sag) ? 0 : sag;
  };

  const calcularEspesorFinalOptimo = (esf, cil, frontCurve, backCurve, diameter, edgeThickness, material) => {
    const esfNum = parseFloat(esf) || 0;
    const dia = parseFloat(diameter) || 0;
    const edge = parseFloat(edgeThickness) || 0;
    const index = getIndex(material);
    const frontCurveNum = parseFloat(frontCurve) || 0;
    const backCurveNum = parseFloat(backCurve) || 0;

    const sagFront = calcularSag(frontCurveNum, dia, index);
    const sagBack = calcularSag(Math.abs(backCurveNum), dia, index);

    let centerThicknessCalc;

    if (esfNum >= 0) {
      const minEdge = Math.max(edge, 0.8);
      centerThicknessCalc = sagFront + sagBack + minEdge;
    } else {
      let minCenter;
      if (material === 'CR39') {
        minCenter = 2.2;
      } else if (material === '1.56') {
        minCenter = 1.5;
      } else {
        minCenter = 1.2;
      }
      centerThicknessCalc = minCenter;
    }

    centerThicknessCalc += POLISHING_ALLOWANCE;
    return centerThicknessCalc.toFixed(2);
  };

  const calcularResultados = (ojo) => {
    const rx = receta[ojo];
    const esf = parseFloat(rx.esf) || 0;
    const cil = parseFloat(rx.cil) || 0;
    const eje = rx.eje || '0';
    const dp = parseFloat(rx.dp) || 0;
    
    const frontCurve = parseFloat(bloque.frontCurve) || 0;
    const backCurveMeasured = parseFloat(bloque.backCurve) || 0;
    const diameter = parseFloat(bloque.diameter) || 0;
    const edgeThicknessMeasured = parseFloat(bloque.edgeThickness) || 0;

    const baseCurve = frontCurve;
    const crossCurve = (baseCurve + Math.abs(cil)).toFixed(2);
    const backCurveForPower = (frontCurve - esf).toFixed(2);
    
    const centerThicknessOptimal = calcularEspesorFinalOptimo(
      esf, cil, frontCurve, backCurveForPower, diameter, edgeThicknessMeasured, receta.material
    );
    
    const aDecentration = (dp / 2).toFixed(2);
    const blockCurve = frontCurve.toFixed(2);
    
    return {
      lensMaterial: receta.material,
      lapMaster: '(None)',
      blankFrontCurve: frontCurve.toFixed(2),
      blankBackCurve: backCurveMeasured.toFixed(2),
      blankDiameter: diameter.toFixed(2),
      blankEdgeThickness: edgeThicknessMeasured.toFixed(2),
      baseCurve: baseCurve.toFixed(2),
      crossCurve: crossCurve,
      cylinderAxis: eje,
      centerThickness: centerThicknessOptimal,
      aDecentration: aDecentration,
      bDecentration: '0.00',
      prismPower: '0.00',
      prismAngle: '0',
      blockCurve: blockCurve,
      ringHeight: '11.80',
      ringDiameter: '60.00',
      cribDiameter: '0.00'
    };
  };

  const copiar = (texto, campo) => {
    navigator.clipboard.writeText(texto);
    setCopiedField(campo);
    setTimeout(() => setCopiedField(null), 2000);
  };

  const imprimir = () => window.print();

  const tooltips = {
    esf: { titulo: "Esfera (ESF)", contenido: "Es el poder esférico de la prescripción. Valores positivos (+) corrigen hipermetropía, valores negativos (-) corrigen miopía. Se mide en dioptrías." },
    cil: { titulo: "Cilindro (CIL)", contenido: "Corrige el astigmatismo. Indica la diferencia de poder entre los dos meridianos principales del ojo. Generalmente es negativo." },
    eje: { titulo: "Eje (EJE)", contenido: "Ubicación del astigmatismo en grados (0-180°). Indica la orientación del meridiano donde NO hay cilindro." },
    add: { titulo: "Adición (ADD)", contenido: "Poder adicional para visión cercana en lentes bifocales o progresivos. Siempre es positivo." },
    dp: { titulo: "Distancia Pupilar (DP)", contenido: "Distancia entre las pupilas en milímetros. Se usa para calcular la decentración." },
    frontCurve: { titulo: "Front Curve", contenido: "Curva convexa que ya viene tallada de fábrica en el bloque semi-finished. Se mide con lens clock." },
    backCurve: { titulo: "Back Curve", contenido: "Curva posterior del bloque antes de tallar. En bloques semi-finished suele tener una ligera curvatura." },
    diameter: { titulo: "Diámetro", contenido: "Diámetro total del bloque en milímetros. Se lee de la caja o se mide directamente." },
    centerThickness: { titulo: "Espesor del Centro", contenido: "Espesor actual del bloque en el centro, medido antes de tallar." },
    edgeThickness: { titulo: "Espesor del Borde", contenido: "Espesor del bloque en el borde." },
    centerThicknessResult: { titulo: "Center Thickness (Calculado)", contenido: "Espesor central ÓPTIMO calculado. Incluye 0.25mm adicionales para compensar el desgaste del fining y pulido." },
    baseCurve: { titulo: "Base Curve", contenido: "Curva base del lente final. En semi-finished es igual a la Front Curve del bloque." },
    crossCurve: { titulo: "Cross Curve", contenido: "Para lentes tóricos. Se calcula: Base Curve + |Cilindro|." },
    aDecentration: { titulo: "A Decentration", contenido: "Decentración horizontal calculada como DP/2." }
  };

  const Tooltip = ({ id, children }) => (
    <div className="relative inline-block">
      {children}
      <button
        onMouseEnter={() => setHoveredTooltip(id)}
        onMouseLeave={() => setHoveredTooltip(null)}
        className={`ml-1 inline-flex items-center justify-center w-4 h-4 sm:w-5 sm:h-5 rounded-full transition-colors no-print ${
          darkMode ? 'bg-blue-900 hover:bg-blue-800' : 'bg-blue-100 hover:bg-blue-200'
        }`}
      >
        <HelpCircle className={`w-3 h-3 sm:w-3.5 sm:h-3.5 ${darkMode ? 'text-yellow-400' : 'text-blue-900'}`} />
      </button>
      {hoveredTooltip === id && tooltips[id] && (
        <div className={`absolute z-50 w-64 sm:w-80 p-3 sm:p-4 rounded-lg shadow-2xl left-0 top-full mt-2 animate-fadeIn ${
          darkMode ? 'bg-slate-800 text-white' : 'bg-slate-800 text-white'
        }`}>
          <div className={`font-bold text-sm sm:text-base mb-2 ${darkMode ? 'text-yellow-400' : 'text-yellow-400'}`}>{tooltips[id].titulo}</div>
          <div className="text-xs sm:text-sm leading-relaxed">{tooltips[id].contenido}</div>
          <div className={`absolute -top-2 left-4 w-4 h-4 transform rotate-45 ${darkMode ? 'bg-slate-800' : 'bg-slate-800'}`}></div>
        </div>
      )}
    </div>
  );

  const CampoResultado = ({ label, value, fieldKey, tooltipId }) => (
    <div className={`group flex items-center justify-between p-2 sm:p-3 rounded-lg sm:rounded-xl border transition-all duration-300 hover:shadow-md ${
      darkMode
        ? 'bg-gradient-to-r from-slate-700 to-slate-600 border-slate-600 hover:border-yellow-500'
        : 'bg-gradient-to-r from-slate-50 to-slate-100 border-slate-200 hover:border-blue-900'
    }`}>
      <Tooltip id={tooltipId}>
        <span className={`text-xs sm:text-sm font-semibold ${darkMode ? 'text-slate-200' : 'text-slate-700'}`}>{label}</span>
      </Tooltip>
      <div className="flex items-center gap-2 sm:gap-3">
        <span className={`text-sm sm:text-base font-bold px-2 sm:px-3 py-1 rounded-lg ${
          darkMode ? 'text-yellow-400 bg-slate-800' : 'text-blue-900 bg-white'
        }`}>{value}</span>
        <button
          onClick={() => copiar(value, fieldKey)}
          className={`p-1.5 sm:p-2 rounded-lg transition-all duration-200 transform hover:scale-110 no-print ${
            darkMode ? 'hover:bg-slate-600' : 'hover:bg-blue-100'
          }`}
        >
          {copiedField === fieldKey ? (
            <Check className="w-3 h-3 sm:w-4 sm:h-4 text-green-500" />
          ) : (
            <Copy className={`w-3 h-3 sm:w-4 sm:h-4 ${darkMode ? 'text-slate-400 group-hover:text-yellow-400' : 'text-slate-400 group-hover:text-blue-900'}`} />
          )}
        </button>
      </div>
    </div>
  );

  const resultadosOD = calcularResultados('OD');
  const resultadosOI = calcularResultados('OI');

  return (
    <div className={`min-h-screen p-2 sm:p-4 transition-colors duration-300 ${
      darkMode 
        ? 'bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900' 
        : 'bg-gradient-to-br from-blue-50 via-slate-50 to-yellow-50'
    }`}>
      <div className="max-w-7xl mx-auto">
        
        {/* Header SERVIOPTICA */}
        <div className={`relative rounded-2xl sm:rounded-3xl shadow-2xl p-4 sm:p-8 mb-4 sm:mb-8 overflow-hidden transition-colors duration-300 ${
          darkMode
            ? 'bg-gradient-to-r from-slate-800 via-blue-900 to-slate-800'
            : 'bg-gradient-to-r from-blue-900 via-blue-800 to-blue-900'
        }`}>
          <div className="absolute inset-0 bg-black opacity-20"></div>
          <div className="absolute -right-10 -top-10 w-40 h-40 bg-yellow-400 opacity-20 rounded-full blur-3xl"></div>
          <div className="absolute -left-10 -bottom-10 w-40 h-40 bg-yellow-400 opacity-20 rounded-full blur-3xl"></div>
          
          <div className="relative z-10 flex items-center justify-between">
            <div>
              <div className="flex items-center gap-2 sm:gap-3 mb-2 sm:mb-3">
                <Sparkles className="w-6 h-6 sm:w-10 sm:h-10 text-yellow-400" />
                <div>
                  <h1 className="text-xl sm:text-4xl font-black text-white">SERVIOPTICA</h1>
                  <p className="text-yellow-400 text-xs sm:text-sm font-bold">Sistema SGX PRO</p>
                </div>
              </div>
              <p className="text-blue-100 text-xs sm:text-base font-medium">Sistema Profesional de Tallado Óptico</p>
            </div>
            
            <button
              onClick={() => setDarkMode(!darkMode)}
              className={`p-2 sm:p-3 rounded-xl transition-all duration-300 transform hover:scale-110 no-print ${
                darkMode 
                  ? 'bg-yellow-400 text-slate-900 hover:bg-yellow-300' 
                  : 'bg-blue-800 text-yellow-400 hover:bg-blue-700'
              }`}
            >
              {darkMode ? <Sun className="w-5 h-5 sm:w-6 sm:h-6" /> : <Moon className="w-5 h-5 sm:w-6 sm:h-6" />}
            </button>
          </div>
        </div>

        {/* Progress Steps */}
        <div className="flex items-center justify-center gap-2 sm:gap-4 mb-4 sm:mb-8 no-print overflow-x-auto">
          {[
            { num: 1, label: 'Receta', icon: Eye },
            { num: 2, label: 'Mediciones', icon: Ruler },
            { num: 3, label: 'Resultados', icon: Calculator }
          ].map((s, idx) => (
            <React.Fragment key={s.num}>
              <div className={`flex items-center gap-1 sm:gap-2 px-3 sm:px-6 py-2 sm:py-3 rounded-lg sm:rounded-xl font-bold text-xs sm:text-base transition-all duration-300 whitespace-nowrap ${
                step === s.num 
                  ? darkMode
                    ? 'bg-blue-600 text-white shadow-lg scale-105'
                    : 'bg-blue-900 text-yellow-400 shadow-lg scale-105'
                  : darkMode
                    ? 'bg-slate-700 text-slate-400'
                    : 'bg-white text-slate-400'
              }`}>
                <s.icon className="w-4 h-4 sm:w-5 sm:h-5" />
                <span className="hidden sm:inline">{s.num}. {s.label}</span>
                <span className="sm:hidden">{s.label}</span>
              </div>
              {idx < 2 && <ChevronRight className={`w-4 h-4 sm:w-6 sm:h-6 flex-shrink-0 ${darkMode ? 'text-slate-600' : 'text-slate-300'}`} />}
            </React.Fragment>
          ))}
        </div>

        {/* PASO 1: RECETA */}
        {step === 1 && (
          <div className="space-y-4 sm:space-y-6 animate-fadeIn">
            {/* Material */}
            <div className={`rounded-xl sm:rounded-2xl shadow-xl p-4 sm:p-6 transition-colors duration-300 ${darkMode ? 'bg-slate-800' : 'bg-white'}`}>
              <h2 className={`text-lg sm:text-2xl font-bold mb-3 sm:mb-4 flex items-center gap-2 ${darkMode ? 'text-white' : 'text-slate-800'}`}>
                <div className="w-1.5 sm:w-2 h-6 sm:h-8 bg-gradient-to-b from-blue-900 to-yellow-500 rounded-full"></div>
                Material del Lente
              </h2>
              <div className="grid grid-cols-3 gap-2 sm:gap-4">
                {['CR39', '1.56', '1.67'].map((mat) => (
                  <button
                    key={mat}
                    onClick={() => setReceta({...receta, material: mat})}
                    className={`p-2 sm:p-4 rounded-lg sm:rounded-xl font-bold text-sm sm:text-lg transition-all duration-300 transform hover:scale-105 ${
                      receta.material === mat
                        ? 'bg-gradient-to-r from-blue-900 to-blue-700 text-yellow-400 shadow-lg'
                        : darkMode
                          ? 'bg-slate-700 text-slate-300 hover:bg-slate-600'
                          : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
                    }`}
                  >
                    {mat === 'CR39' ? 'CR-39' : mat}
                  </button>
                ))}
              </div>

              {/* Info material */}
              {receta.material && (
                <div className={`mt-4 sm:mt-6 p-3 sm:p-4 rounded-lg sm:rounded-xl border-2 animate-fadeIn ${
                  darkMode
                    ? 'bg-gradient-to-r from-slate-700 to-slate-600 border-blue-700'
                    : 'bg-gradient-to-r from-blue-50 to-yellow-50 border-blue-200'
                }`}>
                  <h3 className={`font-bold text-sm sm:text-base mb-2 flex items-center gap-2 ${darkMode ? 'text-yellow-400' : 'text-blue-900'}`}>
                    <Sparkles className="w-4 h-4 sm:w-5 sm:h-5" />
                    Guía de Tallado: {receta.material === 'CR39' ? 'CR-39' : receta.material}
                  </h3>
                  <div className={`space-y-2 text-xs sm:text-sm ${darkMode ? 'text-slate-200' : 'text-slate-700'}`}>
                    {receta.material === 'CR39' && (
                      <>
                        <p><span className="font-bold text-yellow-500">Características:</span> Material termoplástico (1.498). Mejor calidad óptica (Abbe 58).</p>
                        <p><span className="font-bold text-yellow-500">Tallado:</span> Desbaste húmedo, fining 1 min, pulido 4-5 min. Espesor mínimo: 2.2mm.</p>
                      </>
                    )}
                    {receta.material === '1.56' && (
                      <>
                        <p><span className="font-bold text-yellow-500">Características:</span> Alto índice medio (1.560). 20% más delgado que CR-39.</p>
                        <p><span className="font-bold text-yellow-500">Tallado:</span> Menos presión, fining 1-1.5 min, pulido 3-4 min. Hardcoat obligatorio. Espesor mínimo: 1.5mm.</p>
                      </>
                    )}
                    {receta.material === '1.67' && (
                      <>
                        <p><span className="font-bold text-yellow-500">Características:</span> Alto índice premium (1.665). 30% más delgado que CR-39.</p>
                        <p><span className="font-bold text-yellow-500">Tallado:</span> Velocidad BAJA, sin presión, pulido 5-6 min. Material DELICADO. Espesor mínimo: 1.2mm.</p>
                      </>
                    )}
                  </div>
                </div>
              )}
            </div>

            {/* Receta OD y OI */}
            <div className="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
              {['OD', 'OI'].map((ojo) => (
                <div key={ojo} className={`rounded-xl sm:rounded-2xl shadow-xl p-4 sm:p-6 transition-all duration-300 ${
                  darkMode ? 'bg-slate-800 hover:shadow-2xl' : 'bg-white hover:shadow-2xl'
                }`}>
                  <div className="flex items-center gap-2 sm:gap-3 mb-4 sm:mb-6">
                    <div className={`p-2 sm:p-3 rounded-lg sm:rounded-xl ${ojo === 'OD' ? 'bg-blue-100' : 'bg-green-100'}`}>
                      <Eye className={`w-4 h-4 sm:w-6 sm:h-6 ${ojo === 'OD' ? 'text-blue-600' : 'text-green-600'}`} />
                    </div>
                    <h3 className={`text-base sm:text-xl font-bold ${darkMode ? 'text-white' : 'text-slate-800'}`}>
                      {ojo === 'OD' ? 'Ojo Derecho' : 'Ojo Izquierdo'}
                    </h3>
                  </div>
                  
                  <div className="space-y-3 sm:space-y-4">
                    {[
                      { key: 'esf', label: 'Esfera (ESF)', placeholder: '+2.50', step: '0.25', tooltip: 'esf' },
                      { key: 'cil', label: 'Cilindro (CIL)', placeholder: '-1.25', step: '0.25', tooltip: 'cil' },
                      { key: 'eje', label: 'Eje (EJE)', placeholder: '180', step: '1', tooltip: 'eje' },
                      { key: 'add', label: 'Adición (ADD)', placeholder: '+2.50', step: '0.25', tooltip: 'add' },
                      { key: 'dp', label: 'DP (mm)', placeholder: '32.0', step: '0.5', tooltip: 'dp' }
                    ].map((campo) => (
                      <div key={campo.key}>
                        <Tooltip id={campo.tooltip}>
                          <label className={`block text-xs sm:text-sm font-bold mb-1 sm:mb-2 ${darkMode ? 'text-slate-200' : 'text-slate-700'}`}>{campo.label}</label>
                        </Tooltip>
                        <input
                          type="number"
                          step={campo.step}
                          value={receta[ojo][campo.key]}
                          onChange={(e) => setReceta({...receta, [ojo]: {...receta[ojo], [campo.key]: e.target.value}})}
                          placeholder={campo.placeholder}
                          className={`w-full p-2 sm:p-3 border-2 rounded-lg sm:rounded-xl transition-all outline-none text-base sm:text-lg font-semibold ${
                            darkMode
                              ? 'bg-slate-700 border-slate-600 text-white focus:border-yellow-400 focus:ring-4 focus:ring-yellow-400 focus:ring-opacity-20'
                              : 'bg-white border-slate-200 text-slate-900 focus:border-blue-900 focus:ring-4 focus:ring-blue-100'
                          }`}
                        />
                      </div>
                    ))}
                  </div>
                </div>
              ))}
            </div>

            <button
              onClick={() => setStep(2)}
              className="w-full bg-gradient-to-r from-blue-900 to-blue-700 text-yellow-400 py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg shadow-xl hover:shadow-2xl transform hover:scale-105 transition-all duration-300 flex items-center justify-center gap-2"
            >
              Continuar a Mediciones
              <ChevronRight className="w-5 h-5 sm:w-6 sm:h-6" />
            </button>
          </div>
        )}

        {/* PASO 2: MEDICIONES */}
        {step === 2 && (
          <div className="space-y-4 sm:space-y-6 animate-fadeIn">
            <div className={`rounded-xl sm:rounded-2xl shadow-xl p-4 sm:p-6 ${darkMode ? 'bg-slate-800' : 'bg-white'}`}>
              <div className="flex items-center gap-2 sm:gap-3 mb-4 sm:mb-6">
                <div className={`p-2 sm:p-3 rounded-lg sm:rounded-xl ${darkMode ? 'bg-yellow-400' : 'bg-blue-100'}`}>
                  <Ruler className={`w-4 h-4 sm:w-6 sm:h-6 ${darkMode ? 'text-slate-900' : 'text-blue-900'}`} />
                </div>
                <h3 className={`text-base sm:text-xl font-bold ${darkMode ? 'text-white' : 'text-slate-800'}`}>
                  Mediciones del Bloque Semi-Finished
                </h3>
              </div>
              
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
                {[
                  { key: 'frontCurve', label: 'Front Curve (Lens Clock)', placeholder: '4.00', tooltip: 'frontCurve' },
                  { key: 'backCurve', label: 'Back Curve (Lens Clock)', placeholder: '0.25', tooltip: 'backCurve' },
                  { key: 'diameter', label: 'Diámetro (mm)', placeholder: '70.00', tooltip: 'diameter' },
                  { key: 'centerThickness', label: 'Espesor Centro (mm)', placeholder: '12.50', tooltip: 'centerThickness' },
                  { key: 'edgeThickness', label: 'Espesor Borde (mm)', placeholder: '1.00', tooltip: 'edgeThickness' }
                ].map((campo) => (
                  <div key={campo.key}>
                    <Tooltip id={campo.tooltip}>
                      <label className={`block text-xs sm:text-sm font-bold mb-1 sm:mb-2 ${darkMode ? 'text-slate-200' : 'text-slate-700'}`}>
                        {campo.label}
                      </label>
                    </Tooltip>
                    <input
                      type="number"
                      step="0.01"
                      value={bloque[campo.key]}
                      onChange={(e) => setBloque({...bloque, [campo.key]: e.target.value})}
                      placeholder={campo.placeholder}
                      className={`w-full p-2 sm:p-3 border-2 rounded-lg sm:rounded-xl transition-all outline-none text-base sm:text-lg font-semibold ${
                        darkMode
                          ? 'bg-slate-700 border-slate-600 text-white focus:border-yellow-400 focus:ring-4 focus:ring-yellow-400 focus:ring-opacity-20'
                          : 'bg-white border-slate-200 text-slate-900 focus:border-blue-900 focus:ring-4 focus:ring-blue-100'
                      }`}
                    />
                  </div>
                ))}
              </div>
            </div>

            <div className="flex flex-col sm:flex-row gap-3 sm:gap-4">
              <button
                onClick={() => setStep(1)}
                className={`flex-1 py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg transition-all duration-300 ${
                  darkMode
                    ? 'bg-slate-700 text-slate-200 hover:bg-slate-600'
                    : 'bg-slate-200 text-slate-700 hover:bg-slate-300'
                }`}
              >
                ← Volver
              </button>
              <button
                onClick={() => setStep(3)}
                className="flex-1 bg-gradient-to-r from-blue-900 to-blue-700 text-yellow-400 py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg shadow-xl hover:shadow-2xl transform hover:scale-105 transition-all duration-300 flex items-center justify-center gap-2"
              >
                Calcular
                <Calculator className="w-5 h-5 sm:w-6 sm:h-6" />
              </button>
            </div>
          </div>
        )}

        {/* PASO 3: RESULTADOS */}
        {step === 3 && (
          <div className="space-y-4 sm:space-y-6 animate-fadeIn">
            
            {/* Explicación */}
            <div className={`border-2 rounded-xl sm:rounded-2xl p-4 sm:p-6 ${
              darkMode
                ? 'bg-gradient-to-r from-slate-700 to-slate-600 border-yellow-500'
                : 'bg-gradient-to-r from-amber-50 to-orange-50 border-amber-200'
            }`}>
              <h3 className={`font-bold text-base sm:text-lg mb-3 flex items-center gap-2 ${darkMode ? 'text-yellow-400' : 'text-amber-900'}`}>
                <Calculator className="w-5 h-5 sm:w-6 sm:h-6" />
                ¿De dónde salen estos valores?
              </h3>
              <div className={`space-y-3 text-xs sm:text-sm ${darkMode ? 'text-slate-200' : 'text-amber-900'}`}>
                <div className={`p-3 rounded-lg ${darkMode ? 'bg-slate-800 bg-opacity-60' : 'bg-white bg-opacity-60'}`}>
                  <p className="font-bold mb-1">📏 Valores Medidos: Blank Front/Back Curve (lens clock), Diameter (calibrador), Cylinder Axis (receta)</p>
                </div>
                <div className={`p-3 rounded-lg ${darkMode ? 'bg-slate-800 bg-opacity-60' : 'bg-white bg-opacity-60'}`}>
                  <p className="font-bold mb-1">🧮 Valores Calculados: Base Curve = Front Curve, Cross Curve = Base + |Cil|, Center Thickness (espesor óptimo + 0.25mm para fining/pulido)</p>
                </div>
              </div>
            </div>

            {/* Botones */}
            <div className="flex flex-col sm:flex-row gap-3 no-print">
              <button
                onClick={imprimir}
                className="flex-1 bg-gradient-to-r from-green-600 to-teal-600 text-white py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg shadow-xl hover:shadow-2xl transform hover:scale-105 transition-all duration-300 flex items-center justify-center gap-2"
              >
                <Printer className="w-5 h-5 sm:w-6 sm:h-6" />
                Imprimir
              </button>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
              {/* OD */}
              <div className={`rounded-xl sm:rounded-2xl shadow-xl p-4 sm:p-6 print-break-inside-avoid ${darkMode ? 'bg-slate-800' : 'bg-white'}`}>
                <div className={`flex items-center gap-2 sm:gap-3 mb-4 sm:mb-6 pb-3 sm:pb-4 border-b-2 ${darkMode ? 'border-blue-700' : 'border-blue-100'}`}>
                  <div className="p-2 sm:p-3 rounded-lg sm:rounded-xl bg-blue-100">
                    <Eye className="w-4 h-4 sm:w-6 sm:h-6 text-blue-600" />
                  </div>
                  <h3 className={`text-base sm:text-xl font-bold ${darkMode ? 'text-white' : 'text-slate-800'}`}>Ojo Derecho (OD)</h3>
                </div>
                <div className="space-y-2 sm:space-y-3">
                  <CampoResultado label="Lens Material" value={resultadosOD.lensMaterial} fieldKey="od-mat" />
                  <CampoResultado label="Blank Front Curve" value={resultadosOD.blankFrontCurve} fieldKey="od-bfc" tooltipId="frontCurve" />
                  <CampoResultado label="Blank Back Curve" value={resultadosOD.blankBackCurve} fieldKey="od-bbc" tooltipId="backCurve" />
                  <CampoResultado label="Blank Diameter" value={resultadosOD.blankDiameter} fieldKey="od-bd" />
                  <CampoResultado label="Blank Edge Thickness" value={resultadosOD.blankEdgeThickness} fieldKey="od-bet" />
                  <CampoResultado label="Base Curve" value={resultadosOD.baseCurve} fieldKey="od-bc" tooltipId="baseCurve" />
                  <CampoResultado label="Cross Curve" value={resultadosOD.crossCurve} fieldKey="od-cc" tooltipId="crossCurve" />
                  <CampoResultado label="Cylinder Axis" value={resultadosOD.cylinderAxis} fieldKey="od-ca" />
                  <CampoResultado label="Center Thickness" value={resultadosOD.centerThickness} fieldKey="od-ct" tooltipId="centerThicknessResult" />
                  <CampoResultado label="A Decentration" value={resultadosOD.aDecentration} fieldKey="od-ad" tooltipId="aDecentration" />
                  <CampoResultado label="B Decentration" value={resultadosOD.bDecentration} fieldKey="od-bd2" />
                  <CampoResultado label="Block Curve" value={resultadosOD.blockCurve} fieldKey="od-blc" />
                  <CampoResultado label="Ring Height" value={resultadosOD.ringHeight} fieldKey="od-rh" />
                  <CampoResultado label="Ring Diameter" value={resultadosOD.ringDiameter} fieldKey="od-rd" />
                </div>
              </div>

              {/* OI */}
              <div className={`rounded-xl sm:rounded-2xl shadow-xl p-4 sm:p-6 print-break-inside-avoid ${darkMode ? 'bg-slate-800' : 'bg-white'}`}>
                <div className={`flex items-center gap-2 sm:gap-3 mb-4 sm:mb-6 pb-3 sm:pb-4 border-b-2 ${darkMode ? 'border-green-700' : 'border-green-100'}`}>
                  <div className="p-2 sm:p-3 rounded-lg sm:rounded-xl bg-green-100">
                    <Eye className="w-4 h-4 sm:w-6 sm:h-6 text-green-600" />
                  </div>
                  <h3 className={`text-base sm:text-xl font-bold ${darkMode ? 'text-white' : 'text-slate-800'}`}>Ojo Izquierdo (OI)</h3>
                </div>
                <div className="space-y-2 sm:space-y-3">
                  <CampoResultado label="Lens Material" value={resultadosOI.lensMaterial} fieldKey="oi-mat" />
                  <CampoResultado label="Blank Front Curve" value={resultadosOI.blankFrontCurve} fieldKey="oi-bfc" tooltipId="frontCurve" />
                  <CampoResultado label="Blank Back Curve" value={resultadosOI.blankBackCurve} fieldKey="oi-bbc" tooltipId="backCurve" />
                  <CampoResultado label="Blank Diameter" value={resultadosOI.blankDiameter} fieldKey="oi-bd" />
                  <CampoResultado label="Blank Edge Thickness" value={resultadosOI.blankEdgeThickness} fieldKey="oi-bet" />
                  <CampoResultado label="Base Curve" value={resultadosOI.baseCurve} fieldKey="oi-bc" tooltipId="baseCurve" />
                  <CampoResultado label="Cross Curve" value={resultadosOI.crossCurve} fieldKey="oi-cc" tooltipId="crossCurve" />
                  <CampoResultado label="Cylinder Axis" value={resultadosOI.cylinderAxis} fieldKey="oi-ca" />
                  <CampoResultado label="Center Thickness" value={resultadosOI.centerThickness} fieldKey="oi-ct" tooltipId="centerThicknessResult" />
                  <CampoResultado label="A Decentration" value={resultadosOI.aDecentration} fieldKey="oi-ad" tooltipId="aDecentration" />
                  <CampoResultado label="B Decentration" value={resultadosOI.bDecentration} fieldKey="oi-bd2" />
                  <CampoResultado label="Block Curve" value={resultadosOI.blockCurve} fieldKey="oi-blc" />
                  <CampoResultado label="Ring Height" value={resultadosOI.ringHeight} fieldKey="oi-rh" />
                  <CampoResultado label="Ring Diameter" value={resultadosOI.ringDiameter} fieldKey="oi-rd" />
                </div>
              </div>
            </div>

            <div className="flex flex-col sm:flex-row gap-3 sm:gap-4 no-print">
              <button
                onClick={() => setStep(2)}
                className={`flex-1 py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg transition-all duration-300 ${
                  darkMode
                    ? 'bg-slate-700 text-slate-200 hover:bg-slate-600'
                    : 'bg-slate-200 text-slate-700 hover:bg-slate-300'
                }`}
              >
                ← Volver
              </button>
              <button
                onClick={() => setStep(1)}
                className="flex-1 bg-gradient-to-r from-blue-900 to-blue-700 text-yellow-400 py-3 sm:py-4 rounded-xl sm:rounded-2xl font-bold text-base sm:text-lg shadow-xl hover:shadow-2xl transform hover:scale-105 transition-all duration-300"
              >
                Nueva Orden
              </button>
            </div>
          </div>
        )}
      </div>

      <style>{`
        @keyframes fadeIn {
          from { opacity: 0; transform: translateY(20px); }
          to { opacity: 1; transform: translateY(0); }
        }
        .animate-fadeIn { animation: fadeIn 0.5s ease-out; }
        @media print {
          body { background: white !important; }
          .no-print { display: none !important; }
          .print-break-inside-avoid { break-inside: avoid; page-break-inside: avoid; }
          @page { margin: 1cm; }
        }
      `}</style>
    </div>
  );
}
