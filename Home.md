Welcome to the kzb-transmission wiki!export default function KzbTransmissionLanding() {
  const phone = "+7 707 558 75 40";
  const phoneHref = "tel:+77075587540";
  const whatsappHref = "https://wa.me/77075587540";
  const address = "Астана, Шугыла 23/2";
  const hours = "Ежедневно с 10:00 до 20:00";
  const features = [
    {
      title: "Ремонт АКПП / CVT / DSG",
      desc: "Диагностика, ремонт, обслуживание всех типов автоматов: гидротрансформатор, вариатор, робот.",
      icon: "⚙️",
    },
    {
      title: "Гидроблоки и соленоиды",
      desc: "Промывка, ремонт, адаптация. Работаем с U660/U760, Jatco JF015/JF011/JF017 и др.",
      icon: "🛠️",
    },
    {
      title: "Замена масла и фильтров",
      desc: "Подбор ATF под спецификацию. Частичная/полная замена с промывкой радиатора.",
      icon: "🧴",
    },
    {
      title: "Компьютерная диагностика",
      desc: "Сканирование, чтение параметров в реальном времени, тесты исполнительных механизмов.",
      icon: "💻",
    },
  ];

  const faqs = [
    {
      q: "Сколько стоит диагностика?",
      a: "Сейчас действует акция: компьютерная диагностика — бесплатно. При необходимости — расширенная диагностика по согласованию.",
    },
    {
      q: "Сколько занимает ремонт?",
      a: "Обычно от 1 дня до 3–5 дней в зависимости от узла и наличия запчастей. Согласовываем сроки заранее.",
    },
    {
      q: "Даете ли гарантию?",
      a: "Да, предоставляем гарантию на выполненные работы и использованные запчасти.",
    },
    {
      q: "Какие марки обслуживаете?",
      a: "Работаем со всеми популярными марками: Toyota, Nissan, Hyundai/Kia, Honda, VAG и др.",
    },
  ];

  return (
    <div className="min-h-screen bg-neutral-50 text-neutral-900">
      {/* JSON-LD for SEO */}
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify({
            '@context': 'https://schema.org',
            '@type': 'AutoRepair',
            name: 'Kzb Transmission',
            address: { '@type': 'PostalAddress', addressLocality: 'Астана', streetAddress: 'Шугыла 23/2', addressCountry: 'KZ' },
            telephone: '+77705587540',
            openingHours: 'Mo-Su 10:00-20:00',
            url: 'https://example.com/kzb-transmission',
            description:
              'Ремонт АКПП, CVT и DSG в Астане. Бесплатная диагностика. Профессиональный ремонт гидроблоков, соленоидов, замена масла АКПП.',
            areaServed: 'Астана',
            sameAs: ['https://instagram.com/', 'https://tiktok.com/'],
            makesOffer: [
              { '@type': 'Offer', name: 'Диагностика АКПП бесплатно' },
              { '@type': 'Offer', name: 'Ремонт вариатора JF015/JF011/JF017' },
            ],
          }),
        }}
      />

      {/* Sticky Top Bar */}
      <div className="sticky top-0 z-40 border-b bg-white/80 backdrop-blur">
        <div className="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
          <div className="flex items-center gap-2">
            <div className="h-8 w-8 rounded-full bg-neutral-900 text-white grid place-items-center text-sm">⚙️</div>
            <div className="font-semibold">Kzb Transmission</div>
          </div>
          <div className="flex items-center gap-2 text-sm">
            <a href={phoneHref} className="rounded-full border px-3 py-1.5 hover:bg-neutral-100">{phone}</a>
            <a href={whatsappHref} target="_blank" className="rounded-full bg-neutral-900 px-3 py-1.5 text-white hover:bg-neutral-800">WhatsApp</a>
          </div>
        </div>
      </div>

      {/* Hero */}
      <section className="relative">
        <div className="mx-auto grid max-w-6xl grid-cols-1 gap-8 px-4 py-12 md:grid-cols-2 md:py-20">
          <div className="flex flex-col justify-center">
            <h1 className="text-3xl font-extrabold tracking-tight md:text-5xl">
              Ремонт АКПП в Астане
            </h1>
            <p className="mt-4 text-lg text-neutral-700">
              Профессионально ремонтируем АКПП, CVT и DSG. <span className="font-semibold">Компьютерная диагностика — бесплатно</span>. Работаем аккуратно, честно и с гарантией.
            </p>
            <div className="mt-6 flex flex-wrap items-center gap-3">
              <a href={phoneHref} className="rounded-xl bg-neutral-900 px-5 py-3 text-white shadow hover:bg-neutral-800">
                Позвонить сейчас
              </a>
              <a href={whatsappHref} target="_blank" className="rounded-xl border px-5 py-3 hover:bg-neutral-100">
                Написать в WhatsApp
              </a>
              <span className="text-sm text-neutral-600">{hours}</span>
            </div>
            <div className="mt-6 rounded-2xl border bg-white p-4 shadow-sm">
              <div className="flex items-start gap-3">
                <div className="text-2xl">🎁</div>
                <div>
                  <div className="font-semibold">Акция: бесплатная диагностика</div>
                  <div className="text-sm text-neutral-600">Сканирование ошибок, чтение параметров и рекомендации по ремонту.</div>
                </div>
              </div>
            </div>
          </div>
          <div className="relative">
            <div className="aspect-[4/3] w-full overflow-hidden rounded-2xl border bg-gradient-to-br from-neutral-100 to-neutral-200 shadow-inner">
              <div className="flex h-full w-full items-center justify-center">
                <div className="rounded-2xl bg-white p-4 shadow">
                  <div className="text-center text-6xl">⚙️⭐️</div>
                  <div className="mt-2 text-center text-sm text-neutral-600">Логотип Kzb Transmission</div>
                </div>
              </div>
            </div>
            <div className="absolute -bottom-5 -left-5 rotate-[-3deg] rounded-xl bg-white px-4 py-2 text-sm shadow">
              Диагностика сегодня — бесплатно
            </div>
          </div>
        </div>
      </section>

      {/* Features */}
      <section className="border-t bg-white">
        <div className="mx-auto max-w-6xl px-4 py-14">
          <h2 className="text-2xl font-bold md:text-3xl">Что мы делаем</h2>
          <p className="mt-2 text-neutral-600">Полный цикл работ по автоматическим трансмиссиям</p>
          <div className="mt-8 grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4">
            {features.map((f, i) => (
              <div key={i} className="rounded-2xl border bg-white p-5 shadow-sm transition hover:shadow">
                <div className="text-2xl">{f.icon}</div>
                <div className="mt-3 font-semibold">{f.title}</div>
                <div className="mt-1 text-sm text-neutral-600">{f.desc}</div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Proof / badges */}
      <section>
        <div className="mx-auto max-w-6xl px-4 py-14">
          <div className="grid grid-cols-1 gap-6 md:grid-cols-3">
            <div className="rounded-2xl border bg-white p-6 shadow-sm">
              <div className="text-xl font-semibold">Опыт и диагностика</div>
              <div className="mt-2 text-sm text-neutral-600">Работа с популярными трансмиссиями: Jatco, Aisin, ZF, DSG. Параметрические тесты, адаптации.</div>
            </div>
            <div className="rounded-2xl border bg-white p-6 shadow-sm">
              <div className="text-xl font-semibold">Честная смета</div>
              <div className="mt-2 text-sm text-neutral-600">Показываем детали, согласовываем бюджет до начала работ.</div>
            </div>
            <div className="rounded-2xl border bg-white p-6 shadow-sm">
              <div className="text-xl font-semibold">Гарантия</div>
              <div className="mt-2 text-sm text-neutral-600">Гарантийные обязательства на работу и запчасти. Подробности при оформлении заказа.</div>
            </div>
          </div>
        </div>
      </section>

      {/* CTA strip */}
      <section className="border-y bg-neutral-900">
        <div className="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 px-4 py-8 text-white md:flex-row">
          <div>
            <div className="text-lg font-semibold">Нужна консультация по АКПП?</div>
            <div className="text-sm text-neutral-300">Ответим, подскажем, запишем на бесплатную диагностику.</div>
          </div>
          <div className="flex gap-3">
            <a href={phoneHref} className="rounded-xl bg-white px-5 py-3 text-neutral-900 hover:bg-neutral-200">Позвонить</a>
            <a href={whatsappHref} target="_blank" className="rounded-xl border border-white px-5 py-3 hover:bg-white/10">WhatsApp</a>
          </div>
        </div>
      </section>

      {/* Reviews */}
      <section>
        <div className="mx-auto max-w-6xl px-4 py-14">
          <h2 className="text-2xl font-bold md:text-3xl">Отзывы клиентов</h2>
          <div className="mt-6 grid grid-cols-1 gap-4 md:grid-cols-3">
            {[1, 2, 3].map((n) => (
              <div key={n} className="rounded-2xl border bg-white p-5 shadow-sm">
                <div className="text-sm text-neutral-700">
                  “АКПП дергалась на Sonata — нашли причину и за день сделали. Теперь всё мягко. Рекомендую!”
                </div>
                <div className="mt-3 text-xs text-neutral-500">— Клиент из Астаны</div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* FAQ */}
      <section className="border-t bg-white">
        <div className="mx-auto max-w-6xl px-4 py-14">
          <h2 className="text-2xl font-bold md:text-3xl">Частые вопросы</h2>
          <div className="mt-6 divide-y rounded-2xl border bg-white">
            {faqs.map((f, i) => (
              <details key={i} className="group px-5 py-4 open:bg-neutral-50">
                <summary className="cursor-pointer list-none font-medium">{f.q}</summary>
                <div className="mt-2 text-sm text-neutral-600">{f.a}</div>
              </details>
            ))}
          </div>
        </div>
      </section>

      {/* Map & Contact */}
      <section className="border-t">
        <div className="mx-auto max-w-6xl px-4 py-14">
          <div className="grid grid-cols-1 gap-6 md:grid-cols-2">
            <div>
              <h2 className="text-2xl font-bold md:text-3xl">Контакты</h2>
              <div className="mt-4 space-y-2 text-neutral-700">
                <div><span className="font-medium">Телефон:</span> <a className="underline" href={phoneHref}>{phone}</a></div>
                <div><span className="font-medium">Адрес:</span> {address}</div>
                <div><span className="font-medium">График:</span> {hours}</div>
                <div className=\"pt-2 text-sm text-neutral-500\">Заезд со стороны ул. Шугыла. Уточнения по телефону.</div>
              </div>
              <div className="mt-6 flex gap-3">
                <a href={phoneHref} className="rounded-xl bg-neutral-900 px-5 py-3 text-white hover:bg-neutral-800">Записаться</a>
                <a href={whatsappHref} target="_blank" className="rounded-xl border px-5 py-3 hover:bg-neutral-100">Задать вопрос</a>
              </div>
            </div>
            <div>
              <div className="aspect-[4/3] overflow-hidden rounded-2xl border">
                <iframe
                  title="Kzb Transmission на карте"
                  src="https://www.google.com/maps?q=%D0%90%D1%81%D1%82%D0%B0%D0%BD%D0%B0%2C%20%D0%A8%D1%83%D0%B3%D1%8B%D0%BB%D0%B0%2023%2F2&output=embed"
                  className="h-full w-full"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t bg-white">
        <div className="mx-auto max-w-6xl px-4 py-10 text-sm text-neutral-500">
          <div className="font-medium text-neutral-700">Kzb Transmission</div>
          <div>Ремонт АКПП • {address} • {hours}</div>
          <div className="mt-2">© {new Date().getFullYear()} Kzb Transmission. Все права защищены.</div>
        </div>
      </footer>

      {/* Floating call button */}
      <a
        href={phoneHref}
        className="fixed bottom-5 right-5 rounded-full bg-neutral-900 px-5 py-3 text-white shadow-lg hover:bg-neutral-800"
      >
        📞 Позвонить
      </a>
    </div>
  );
}
