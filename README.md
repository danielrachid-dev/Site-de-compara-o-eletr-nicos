# Site-de-compara-o-eletr-nicos
Um site para você comparar  aparelhos eletrônicos antes de comprar 
import React, { useState, useMemo } from 'react';

// Single-file React component ready to paste into a create-react-app / Vite project
// Default export a component called App
// Styling uses Tailwind classes (the project should have Tailwind configured).

export default function App() {
  // ---------- Sample datasets (you can replace with live API fetches) ----------
  const sampleParts = {
    cpus: [
      { id: 'cpu1', name: 'Intel Core i5-12400F', socket: 'LGA1700', tdp: 65 },
      { id: 'cpu2', name: 'Intel Core i7-12700K', socket: 'LGA1700', tdp: 125 },
      { id: 'cpu3', name: 'AMD Ryzen 5 5600X', socket: 'AM4', tdp: 65 },
    ],
    mobos: [
      { id: 'mobo1', name: 'ASUS PRIME B660M-A', socket: 'LGA1700', ramType: 'DDR4', formFactor: 'mATX' },
      { id: 'mobo2', name: 'MSI MAG B550 TOMAHAWK', socket: 'AM4', ramType: 'DDR4', formFactor: 'ATX' },
    ],
    rams: [
      { id: 'ram1', name: 'Corsair Vengeance 16GB DDR4-3200', type: 'DDR4', sizeGB: 16 },
      { id: 'ram2', name: 'G.Skill Ripjaws 32GB DDR4-3600', type: 'DDR4', sizeGB: 32 },
    ],
    gpus: [
      { id: 'gpu1', name: 'NVIDIA RTX 3060', tdp: 170, lengthMm: 242 },
      { id: 'gpu2', name: 'NVIDIA RTX 4070', tdp: 200, lengthMm: 267 },
    ],
    psus: [
      { id: 'psu1', name: 'Corsair RM650 650W 80+ Gold', watt: 650 },
      { id: 'psu2', name: 'Seasonic Focus 750W 80+ Gold', watt: 750 },
    ],
    storages: [
      { id: 's1', name: 'Samsung 970 EVO Plus 1TB (NVMe)' },
      { id: 's2', name: 'Crucial MX500 1TB (SATA)' },
    ],
  };

  const samplePhones = [
    { id: 'p1', name: 'Phone A', cpu: 'Snapdragon 8 Gen 2', ramGB: 12, price: 2499, link: '#' },
    { id: 'p2', name: 'Phone B', cpu: 'MediaTek Dimensity 8200', ramGB: 8, price: 1799, link: '#' },
  ];

  // ---------- State ----------
  const [parts, setParts] = useState(sampleParts);
  const [phones, setPhones] = useState(samplePhones);

  const [build, setBuild] = useState({ cpu: null, mobo: null, ram: null, gpu: null, psu: null, storage: null });
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('cpus');

  // Price list store (users or a backend can populate this)
  const [prices, setPrices] = useState({
    // partId: [ { vendor: 'Kabum', price: 1299.99, link: 'https://...' }, ... ]
    cpu1: [
      { vendor: 'Loja X', price: 899.9, link: '#' },
      { vendor: 'Loja Y', price: 919.0, link: '#' },
    ],
    cpu3: [
      { vendor: 'Loja Z', price: 799.0, link: '#' },
    ],
  });

  // ---------- Helpers: compatibility checks ----------
  function checkCompatibility(currentBuild) {
    const issues = [];
    const { cpu, mobo, ram, gpu, psu } = currentBuild;
    if (cpu && mobo && cpu.socket !== mobo.socket) {
      issues.push({ severity: 'error', text: `CPU (${cpu.name}) socket "${cpu.socket}" não é compatível com a placa-mãe (${mobo.name}) socket "${mobo.socket}".` });
    }
    if (mobo && ram && mobo.ramType && ram.type && mobo.ramType !== ram.type) {
      issues.push({ severity: 'error', text: `RAM (${ram.name}) tipo "${ram.type}" não compatível com a placa-mãe (${mobo.name}) que aceita "${mobo.ramType}".` });
    }
    // PSU watt estimation
    if (psu && gpu && cpu) {
      const estimated = (gpu.tdp || 0) + (cpu.tdp || 0) + 150; // simple headroom
      if (psu.watt < estimated) {
        issues.push({ severity: 'warning', text: `PSU (${psu.name}) pode ser insuficiente. Estimativa de consumo: ${estimated}W, PSU: ${psu.watt}W.` });
      }
    }

    // GPU length check (if mobo/formFactor implies small case, we would need case length)
    return issues;
  }

  const compatibilityIssues = useMemo(() => checkCompatibility(build), [build]);

  // ---------- UI actions ----------
  function addPrice(partId, vendor, price, link) {
    setPrices(prev => ({ ...prev, [partId]: [...(prev[partId] || []), { vendor, price: Number(price), link }] }));
  }

  function bestPrice(partId) {
    const list = prices[partId] || [];
    if (!list.length) return null;
    return list.reduce((best, cur) => (cur.price < best.price ? cur : best), list[0]);
  }

  // CSV upload for price lists (simple format: partId,vendor,price,link)
  function handlePriceCsvUpload(file) {
    const reader = new FileReader();
    reader.onload = e => {
      const text = e.target.result;
      const lines = text.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
      const newPrices = { ...prices };
      lines.forEach(line => {
        const [partId, vendor, priceStr, link] = line.split(',');
        if (!partId) return;
        const price = Number(priceStr || 0);
        if (!newPrices[partId]) newPrices[partId] = [];
        newPrices[partId].push({ vendor: vendor || 'Importado', price, link: link || '#' });
      });
      setPrices(newPrices);
    };
    reader.readAsText(file);
  }

  // ---------- Render pieces list with search ----------
  const itemsToShow = parts[selectedCategory].filter(p => p.name.toLowerCase().includes(searchQuery.toLowerCase()));

  return (
    <div className="min-h-screen bg-black text-gray-200 p-4">
      <div className="max-w-6xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <h1 className="text-2xl font-bold text-red-600">Comparador: PC & Celular</h1>
          <div className="text-sm text-gray-400">Pronto para GitHub Pages • Tema preto/vermelho</div>
        </header>

        <main className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <section className="md:col-span-1 bg-[#0f0f0f] p-4 rounded-2xl shadow-md">
            <h2 className="font-semibold mb-2">Montar Build</h2>
            <div className="space-y-3">
              {['cpu', 'mobo', 'ram', 'gpu', 'psu', 'storage'].map(slot => (
                <div key={slot} className="flex items-center justify-between">
                  <label className="capitalize mr-2">{slot}</label>
                  <select
                    value={build[slot]?.id || ''}
                    onChange={e => {
                      const id = e.target.value;
                      const listKey = slot === 'psu' ? 'psus' : slot === 'storage' ? 'storages' : `${slot}s`;
                      const item = parts[listKey]?.find(x => x.id === id) || null;
                      setBuild(prev => ({ ...prev, [slot]: item }));
                    }}
                    className="bg-[#0b0b0b] border border-gray-700 rounded p-1 w-40"
                  >
                    <option value="">-- nenhum --</option>
                    {(parts[slot === 'psu' ? 'psus' : slot === 'storage' ? 'storages' : `${slot}s`] || []).map(p => (
                      <option key={p.id} value={p.id}>{p.name}</option>
                    ))}
                  </select>
                </div>
              ))}
            </div>

            <div className="mt-4">
              <h3 className="font-semibold">Checagem de compatibilidade</h3>
              {compatibilityIssues.length === 0 ? (
                <div className="text-green-400">Sem problemas detectados (checagem básica).</div>
              ) : (
                <ul className="list-disc pl-5 text-sm mt-2">
                  {compatibilityIssues.map((it, i) => (
                    <li key={i} className={it.severity === 'error' ? 'text-red-400' : 'text-yellow-400'}>{it.text}</li>
                  ))}
                </ul>
              )}
            </div>
          </section>

          <section className="md:col-span-1 bg-[#0f0f0f] p-4 rounded-2xl shadow-md">
            <h2 className="font-semibold mb-2">Catálogo & Preços</h2>
            <div className="flex gap-2 mb-3">
              <select value={selectedCategory} onChange={e => setSelectedCategory(e.target.value)} className="bg-[#0b0b0b] border border-gray-700 rounded p-1">
                {Object.keys(parts).map(k => <option key={k} value={k}>{k}</option>)}
              </select>
              <input value={searchQuery} onChange={e => setSearchQuery(e.target.value)} placeholder="Pesquisar..." className="bg-[#0b0b0b] border border-gray-700 rounded p-1 flex-1" />
            </div>

            <div className="space-y-2 max-h-72 overflow-auto">
              {itemsToShow.map(item => (
                <div key={item.id} className="p-2 bg-[#080808] rounded flex items-center justify-between">
                  <div>
                    <div className="font-medium">{item.name}</div>
                    <div className="text-xs text-gray-400">{Object.entries(item).filter(([k]) => !['id','name'].includes(k)).map(([k,v]) => `${k}: ${v}`).join(' • ')}</div>
                  </div>
                  <div className="flex flex-col items-end gap-1">
                    <a className="text-xs text-red-500" href={bestPrice(item.id)?.link || '#'}>{bestPrice(item.id) ? `R$ ${bestPrice(item.id).price.toFixed(2)}` : 'sem preço'}</a>
                    <button className="text-xs border border-gray-700 rounded px-2 py-0.5" onClick={() => setBuild(prev => ({ ...prev, [itemTypeForItem(parts, item)]: item }))}>Selecionar</button>
                  </div>
                </div>
              ))}
              {itemsToShow.length === 0 && <div className="text-sm text-gray-500">Nenhum item encontrado.</div>}
            </div>

            <div className="mt-3 border-t border-gray-800 pt-2">
              <h4 className="text-sm font-medium">Adicionar preço rápido</h4>
              <PriceQuickAdd onAdd={addPrice} parts={parts} />
              <div className="text-xs text-gray-400 mt-2">Também é possível subir um CSV formato: partId,vendor,price,link</div>
              <input type="file" accept=".csv" onChange={e => e.target.files?.[0] && handlePriceCsvUpload(e.target.files[0])} className="mt-1 text-xs" />
            </div>
          </section>

          <section className="md:col-span-1 bg-[#0f0f0f] p-4 rounded-2xl shadow-md">
            <h2 className="font-semibold mb-2">Comparativo de Celulares</h2>
            <PhoneComparer phones={phones} onAddPhone={p => setPhones(prev => [...prev, p])} />
          </section>
        </main>

        <section className="mt-6 bg-[#0f0f0f] p-4 rounded-2xl">
          <h3 className="font-semibold mb-2">Resumo da Build e Links recomendados</h3>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            {['cpu','mobo','ram','gpu','psu','storage'].map(slot => (
              <div key={slot} className="bg-[#0b0b0b] p-3 rounded">
                <div className="text-sm text-gray-400">{slot.toUpperCase()}</div>
                <div className="font-medium mt-1">{build[slot]?.name || '—'}</div>
                <div className="text-xs mt-2">
                  {build[slot] && bestPrice(build[slot].id) ? (
                    <a className="text-red-500" href={bestPrice(build[slot].id).link}>Comprar — R$ {bestPrice(build[slot].id).price.toFixed(2)} ({bestPrice(build[slot].id).vendor})</a>
                  ) : (
                    <span className="text-gray-500">Sem link/preço</span>
                  )}
                </div>
              </div>
            ))}
          </div>
        </section>

        <footer className="mt-6 text-xs text-gray-500">Dica: para preços em tempo real, integre APIs de lojas (Kabum, Amazon, Submarino) ou use web scraping num backend e exponha endpoints para este frontend.</footer>
      </div>
    </div>
  );
}

// ---------- Small helper components ----------
function itemTypeForItem(parts, item) {
  for (const k of Object.keys(parts)) {
    if (parts[k].some(p => p.id === item.id)) {
      // map 'psus' -> 'psu', 'storages' -> 'storage'
      if (k === 'psus') return 'psu';
      if (k === 'storages') return 'storage';
      return k.replace(/s$/, '');
    }
  }
  return null;
}

function PriceQuickAdd({ onAdd, parts }) {
  const [partId, setPartId] = useState('');
  const [vendor, setVendor] = useState('');
  const [price, setPrice] = useState('');
  const [link, setLink] = useState('');

  const allParts = Object.values(parts).flat();

  return (
    <div className="mt-2 space-y-2">
      <select value={partId} onChange={e => setPartId(e.target.value)} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 w-full text-xs">
        <option value="">Escolha a peça...</option>
        {allParts.map(p => <option key={p.id} value={p.id}>{p.name} — {p.id}</option>)}
      </select>
      <div className="grid grid-cols-2 gap-2">
        <input value={vendor} onChange={e => setVendor(e.target.value)} placeholder="Loja" className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
        <input value={price} onChange={e => setPrice(e.target.value)} placeholder="Preço (ex: 1299.90)" className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
      </div>
      <input value={link} onChange={e => setLink(e.target.value)} placeholder="Link" className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs w-full" />
      <div className="flex justify-end">
        <button className="text-xs px-3 py-1 rounded border border-gray-700" onClick={() => { if (partId && vendor && price) { onAdd(partId, vendor, price, link); setVendor(''); setPrice(''); setLink(''); setPartId(''); } }}>Adicionar</button>
      </div>
    </div>
  );
}

function PhoneComparer({ phones, onAddPhone }) {
  const [selected, setSelected] = useState([]);
  const [form, setForm] = useState({ name: '', cpu: '', ramGB: '', price: '', link: '' });

  function toggle(id) {
    setSelected(prev => prev.includes(id) ? prev.filter(x => x !== id) : [...prev, id]);
  }

  function addPhone() {
    if (!form.name) return;
    onAddPhone({ id: `user-${Date.now()}`, ...form });
    setForm({ name: '', cpu: '', ramGB: '', price: '', link: '' });
  }

  const selectedPhones = phones.filter(p => selected.includes(p.id));

  return (
    <div>
      <div className="max-h-40 overflow-auto space-y-2">
        {phones.map(p => (
          <div key={p.id} className="flex items-center justify-between p-2 bg-[#080808] rounded">
            <div>
              <div className="font-medium">{p.name}</div>
              <div className="text-xs text-gray-400">{p.cpu} • {p.ramGB}GB</div>
            </div>
            <div className="flex items-center gap-2">
              <div className="text-sm">R$ {p.price?.toFixed ? p.price.toFixed(2) : p.price}</div>
              <input type="checkbox" checked={selected.includes(p.id)} onChange={() => toggle(p.id)} />
            </div>
          </div>
        ))}
      </div>

      <div className="mt-3 text-xs">
        <div className="font-medium">Comparar selecionados</div>
        {selectedPhones.length === 0 ? <div className="text-gray-500">Selecione dois ou mais celulares para comparar.</div> : (
          <table className="w-full text-xs mt-2 border-separate" style={{ borderSpacing: '8px' }}>
            <thead>
              <tr>
                <th>Nome</th>
                {selectedPhones.map(p => <th key={p.id}>{p.name}</th>)}
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>CPU</td>
                {selectedPhones.map(p => <td key={p.id}>{p.cpu}</td>)}
              </tr>
              <tr>
                <td>RAM</td>
                {selectedPhones.map(p => <td key={p.id}>{p.ramGB} GB</td>)}
              </tr>
              <tr>
                <td>Preço</td>
                {selectedPhones.map(p => <td key={p.id}>R$ {p.price?.toFixed ? p.price.toFixed(2) : p.price}</td>)}
              </tr>
              <tr>
                <td>Link</td>
                {selectedPhones.map(p => <td key={p.id}><a className="text-red-500" href={p.link}>{p.link ? 'Comprar' : '-'}</a></td>)}
              </tr>
            </tbody>
          </table>
        )}

        <div className="mt-3 border-t border-gray-800 pt-2">
          <div className="text-xs font-medium mb-1">Adicionar celular manual</div>
          <div className="grid grid-cols-2 gap-2">
            <input placeholder="Nome" value={form.name} onChange={e => setForm(f => ({ ...f, name: e.target.value }))} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
            <input placeholder="CPU" value={form.cpu} onChange={e => setForm(f => ({ ...f, cpu: e.target.value }))} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
            <input placeholder="RAM (GB)" value={form.ramGB} onChange={e => setForm(f => ({ ...f, ramGB: e.target.value }))} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
            <input placeholder="Preço" value={form.price} onChange={e => setForm(f => ({ ...f, price: e.target.value }))} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs" />
            <input placeholder="Link" value={form.link} onChange={e => setForm(f => ({ ...f, link: e.target.value }))} className="bg-[#0b0b0b] border border-gray-700 rounded p-1 text-xs col-span-2" />
          </div>
          <div className="flex justify-end mt-2">
            <button className="px-3 py-1 text-xs rounded border border-gray-700" onClick={addPhone}>Adicionar celular</button>
          </div>
        </div>
      </div>
    </div>
  );
}

// End of file
