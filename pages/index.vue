<template>
<header class="topbar">
    <a class="brand" href="#top" aria-label="回到顶部">
      <span class="mark">京</span>
      <span>京都春日攻略</span>
    </a>
    <nav class="nav" aria-label="页面导航">
      <a href="#route">行程</a>
      <a href="#map">路线</a>
      <a href="#food">美食</a>
      <a href="#budget">预算</a>
      <a href="#tips">清单</a>
    </nav>
  </header>

  <main id="top">
    <section class="hero" aria-label="京都旅行封面">
      <div class="hero-slider" aria-hidden="true">
        <div
          v-for="(season, index) in seasons"
          :key="season.label"
          class="hero-slide"
          :class="{ active: index === currentSeason }"
        >
          <img :src="season.image" alt="">
        </div>
      </div>
      <div class="hero-grid">
        <div>
          <span class="eyebrow">春日花季 · 新手也好走</span>
          <h1>京都春日慢游攻略</h1>
          <p>把伏见稻荷、清水寺、岚山、祇园和春天适合散步的街巷串成一条轻松路线。每天少换乘，多留空白，适合第一次去京都的人。</p>
          <div class="season-controls" aria-label="四季 banner 切换">
            <button
              v-for="(season, index) in seasons"
              :key="season.label"
              class="season-dot"
              :class="{ active: index === currentSeason }"
              type="button"
              :aria-selected="index === currentSeason"
              @click="selectSeason(index)"
            >{{ season.label }}</button>
          </div>
        </div>
        <aside class="quick-panel" aria-label="快速信息">
          <div class="quick-row">
            <span class="quick-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="13" r="8"></circle><path d="M12 9v5l3 2"></path><path d="M9 2h6"></path></svg></span>
            <div><strong>建议天数</strong><span>4 天 3 晚，早出晚归不赶场</span></div>
          </div>
          <div class="quick-row">
            <span class="quick-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="6" y="3" width="12" height="14" rx="3"></rect><path d="M8 9h8"></path><path d="M9 21l3-4 3 4"></path></svg></span>
            <div><strong>移动方式</strong><span>JR + 地铁 + 巴士，单日步行 1.5 万步左右</span></div>
          </div>
          <div class="quick-row">
            <span class="quick-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="6" width="16" height="12" rx="2"></rect><path d="M8 10h8"></path><path d="M9 14h6"></path></svg></span>
            <div><strong>人均预算</strong><span>不含机票约 ¥4,800 - ¥7,200</span></div>
          </div>
          <div class="quick-row">
            <span class="quick-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M5 19c8 0 13-5 14-14"></path><path d="M7 15c0-5 4-8 10-9"></path><path d="M6 18c1-4 4-6 8-6"></path></svg></span>
            <div><strong>最佳季节</strong><span>3-5 月赏樱，10-11 月赏枫</span></div>
          </div>
        </aside>
      </div>
    </section>

    <section aria-label="旅行概览">
      <div class="wrap">
        <div class="section-head">
          <h2>用春天的节奏出发</h2>
          <p>京都春天最值得的是清晨花影和傍晚河风。热门寺社安排在开门前后，午后留给小街、咖啡和鸭川，体力会舒服很多。</p>
        </div>
        <div class="stats">
          <div class="stat"><b>18</b><span>个核心点位，按区域分组</span></div>
          <div class="stat"><b>4</b><span>条日程，不走回头路</span></div>
          <div class="stat"><b>35min</b><span>多数跨区移动控制在半小时左右</span></div>
          <div class="stat"><b>2</b><span>个弹性半天，可睡懒觉或加购物</span></div>
        </div>
      </div>
    </section>

    <section id="route">
      <div class="wrap">
        <div class="section-head">
          <h2>四日行程</h2>
          <p>点击日期切换重点路线。每一天都按「清晨避开人流、午后放慢、晚上吃好」来排。</p>
        </div>
        <div class="tabs" role="tablist" aria-label="选择行程日期">
          <button
            v-for="(tab, index) in dayTabs"
            :key="tab"
            class="tab"
            :class="{ active: index === activeDayIndex }"
            type="button"
            :aria-selected="index === activeDayIndex"
            @click="activeDayIndex = index"
          >{{ tab }}</button>
        </div>
        <div class="day-grid">
          <div class="timeline" aria-live="polite">
            <article v-for="stop in activeDay.stops" :key="stop[0] + stop[1]" class="stop">
              <div class="time">{{ stop[0] }}</div>
              <div>
                <h3>{{ stop[1] }}</h3>
                <p>{{ stop[2] }}</p>
              </div>
              <img class="stop-photo" :src="getStopImage(stop[1])" :alt="stop[1]">
            </article>
          </div>
          <aside class="note">
            <img class="note-photo" :src="activeDay.note.image" :alt="activeDay.note.title">
            <h3>{{ activeDay.note.title }}</h3>
            <ul>
              <li v-for="item in activeDay.note.items" :key="item">{{ item }}</li>
            </ul>
          </aside>
        </div>
      </div>
    </section>

    <section class="map-band" id="map">
      <div class="wrap">
        <div class="section-head">
          <h2>区域路线图</h2>
          <p>住宿建议选四条/河原町/京都站附近。第一次来更推荐四条河原町，晚上吃饭和回酒店都省心。</p>
        </div>
        <div class="map-layout">
          <div class="place-list">
            <div class="place"><span class="pin">1</span><div><b>东山与祇园</b><span>清水寺、二年坂、八坂神社、花见小路</span></div></div>
            <div class="place"><span class="pin">2</span><div><b>岚山</b><span>竹林小径、天龙寺、渡月桥、嵯峨野小火车</span></div></div>
            <div class="place"><span class="pin">3</span><div><b>伏见与宇治</b><span>伏见稻荷大社、宇治平等院、抹茶街</span></div></div>
            <div class="place"><span class="pin">4</span><div><b>市中心</b><span>锦市场、鸭川、先斗町、新风馆</span></div></div>
          </div>
          <div class="visual-map" aria-label="京都旅行路线示意图">
            <svg class="map-layer" viewBox="0 0 900 560" aria-hidden="true" preserveAspectRatio="none">
              <path d="M672 0 C638 80 654 132 705 190 C760 252 756 340 704 420 C674 466 664 505 686 560" fill="none" stroke="#78bdd2" stroke-width="34" stroke-linecap="round" opacity=".5"/>
              <path d="M0 192 C130 180 232 190 346 236 C448 277 544 280 704 232 C784 210 840 207 900 218" fill="none" stroke="#fff9eb" stroke-width="18" stroke-linecap="round"/>
              <path d="M0 192 C130 180 232 190 346 236 C448 277 544 280 704 232 C784 210 840 207 900 218" fill="none" stroke="#d8cda6" stroke-width="3" stroke-linecap="round" stroke-dasharray="10 10"/>
              <path d="M258 0 C295 112 326 214 374 316 C410 393 456 466 510 560" fill="none" stroke="#fff9eb" stroke-width="16" stroke-linecap="round"/>
              <path d="M258 0 C295 112 326 214 374 316 C410 393 456 466 510 560" fill="none" stroke="#d2b883" stroke-width="3" stroke-linecap="round" stroke-dasharray="8 12"/>
              <path d="M58 312 L178 236 L336 252 L428 282 L522 260 L622 216" fill="none" stroke="#f19aaa" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M622 216 L516 306 L548 418" fill="none" stroke="#f19aaa" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M156 132 h130 v70 h-130zM348 118 h120 v86h-120zM116 354 h168v84h-168zM546 96 h150v86h-150zM604 330 h154v86h-154z" fill="#ffffff" opacity=".56" stroke="#dcebdc"/>
              <circle cx="622" cy="216" r="13" fill="#e58b9c"/>
              <circle cx="178" cy="236" r="13" fill="#4f9a67"/>
              <circle cx="548" cy="418" r="13" fill="#67a8c9"/>
              <circle cx="428" cy="282" r="13" fill="#d8ad4f"/>
            </svg>
            <div class="map-pin p1"><span>1</span></div>
            <div class="map-pin p2"><span>2</span></div>
            <div class="map-pin p3"><span>3</span></div>
            <div class="map-pin p4"><span>4</span></div>
            <span class="map-label l1">东山 / 祇园</span>
            <span class="map-label l2">岚山</span>
            <span class="map-label l3">伏见 / 宇治</span>
            <span class="map-label l4">市中心</span>
            <span class="map-compass">N ↑</span>
            <span class="map-scale">约 4 km</span>
          </div>
        </div>
      </div>
    </section>

    <section id="food">
      <div class="wrap">
        <div class="section-head">
          <h2>吃什么更像在旅行</h2>
          <p>不用每天追网红店。把一顿怀石或鳗鱼饭留给预算，把小吃和咖啡放进路线上，幸福感会更稳。</p>
        </div>
        <div class="cards">
          <article class="card">
            <img src="https://images.unsplash.com/photo-1569050467447-ce54b3bbc37d?auto=format&fit=crop&w=900&q=80" alt="日式拉面">
            <div class="card-body">
              <h3>热汤面食</h3>
              <p>清晨出门后，中午安排一碗拉面、乌冬或荞麦面，速度快，补体力，也适合临时改路线。</p>
              <div class="tag-row"><span class="tag">午餐</span><span class="tag">¥70-130</span><span class="tag">少预约</span></div>
            </div>
          </article>
          <article class="card">
            <img src="https://images.unsplash.com/photo-1617196035154-1e7e6e28b0db?auto=format&fit=crop&w=900&q=80" alt="寿司和日式料理">
            <div class="card-body">
              <h3>正式一餐</h3>
              <p>第二或第三晚可以预订寿司、怀石或鳗鱼饭。订 19:30 左右，白天行程结束后不用太赶。</p>
              <div class="tag-row"><span class="tag">晚餐</span><span class="tag">¥350+</span><span class="tag">建议预约</span></div>
            </div>
          </article>
          <article class="card">
            <img src="https://images.unsplash.com/photo-1587888637140-849b25d80ef9?auto=format&fit=crop&w=900&q=80" alt="抹茶甜品">
            <div class="card-body">
              <h3>抹茶甜品</h3>
              <p>宇治留半天给抹茶。热门店排队正常，可以把甜品当下午茶，不要和正餐挤在一起。</p>
              <div class="tag-row"><span class="tag">下午茶</span><span class="tag">¥45-100</span><span class="tag">宇治优先</span></div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="budget">
      <div class="wrap">
        <div class="section-head">
          <h2>预算与交通</h2>
          <p>下面按舒适型自由行估算，不含往返机票。旺季住宿会明显浮动，樱花季和红叶季要提前订。</p>
        </div>
        <div class="budget-layout">
          <div class="budget">
            <h3>人均花费参考</h3>
            <div class="meter">
              <div class="meter-row"><span>住宿</span><div class="bar"><i style="width: 42%"></i></div><strong>¥2,400</strong></div>
              <div class="meter-row"><span>餐饮</span><div class="bar"><i style="width: 28%"></i></div><strong>¥1,600</strong></div>
              <div class="meter-row"><span>交通</span><div class="bar"><i style="width: 12%"></i></div><strong>¥650</strong></div>
              <div class="meter-row"><span>门票</span><div class="bar"><i style="width: 8%"></i></div><strong>¥420</strong></div>
              <div class="meter-row"><span>购物</span><div class="bar"><i style="width: 20%; background: var(--gold)"></i></div><strong>弹性</strong></div>
            </div>
          </div>
          <div class="budget">
            <h3>交通选择</h3>
            <div class="checklist">
              <label class="check"><input type="checkbox" checked><span>关西机场到京都：HARUKA 特急最省心，约 80 分钟到京都站。</span></label>
              <label class="check"><input type="checkbox" checked><span>市内：优先地铁和 JR，巴士用于东山小范围补足。</span></label>
              <label class="check"><input type="checkbox"><span>岚山：京都站出发坐 JR 嵯峨野线，到嵯峨岚山站后步行。</span></label>
              <label class="check"><input type="checkbox"><span>伏见稻荷：JR 奈良线到稻荷站，出站即到鸟居入口。</span></label>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="tips">
      <div class="wrap">
        <div class="section-head">
          <h2>出发前清单</h2>
          <p>这些不是装饰信息，真的会影响旅途体验。把它们提前处理掉，京都就会变得轻很多。</p>
        </div>
        <div class="cards">
          <article class="card">
            <div class="card-body">
              <h3>预约</h3>
              <ul>
                <li>热门晚餐提前 2-4 周订位</li>
                <li>和服体验留出换装与归还时间</li>
                <li>旺季酒店尽量选可免费取消</li>
              </ul>
            </div>
          </article>
          <article class="card">
            <div class="card-body">
              <h3>装备</h3>
              <ul>
                <li>轻便鞋比拍照鞋重要</li>
                <li>随身带零钱与交通卡</li>
                <li>寺社多石板路，行李别太重</li>
              </ul>
            </div>
          </article>
          <article class="card">
            <div class="card-body">
              <h3>节奏</h3>
              <ul>
                <li>热门景点尽量 8 点前抵达</li>
                <li>午后安排室内、咖啡或购物</li>
                <li>每天只设一个必须完成的重点</li>
              </ul>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">
      <span><b>Spring Kyoto Guide</b> · 单页面旅行攻略模板</span>
      <span>适合春日自由行、亲友分享和二次改目的地</span>
    </div>
  </footer>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import seasonSpring from '~/assets/season-spring.png'
import seasonSummer from '~/assets/season-summer.png'
import seasonAutumn from '~/assets/season-autumn.png'
import seasonWinter from '~/assets/season-winter.png'

const seasons = [
  { label: '春', image: seasonSpring },
  { label: '夏', image: seasonSummer },
  { label: '秋', image: seasonAutumn },
  { label: '冬', image: seasonWinter }
]

const dayTabs = ['Day 1 东山', 'Day 2 岚山', 'Day 3 伏见', 'Day 4 市集']

const days = [
      {
        note: {
          title: "今日重点",
          image: "https://images.unsplash.com/photo-1524413840807-0c3cb6fa808d?auto=format&fit=crop&w=900&q=80",
          items: ["清水寺越早越舒服，9 点后人流明显增加。", "二年坂、三年坂适合慢慢拍，不建议拖行李。", "晚上在祇园或先斗町吃饭，回酒店动线最顺。"]
        },
        stops: [
          ["07:30", "清水寺", "从茶碗坂上去，避开大部分旅行团。清晨光线柔和，舞台和京都市景都好看。"],
          ["09:30", "二年坂与三年坂", "沿石板路往八坂塔方向走，途中穿插咖啡、杂货和小甜品。"],
          ["12:00", "祇园午餐", "选荞麦面、鳗鱼饭或亲子丼，别把午餐排得太远。"],
          ["15:30", "八坂神社到鸭川", "下午从神社慢慢走到鸭川，坐在河边休息半小时。"],
          ["19:00", "先斗町晚餐", "窄巷餐厅密集，预算高的店尽量提前预约。"]
        ]
      },
      {
        note: {
          title: "今日重点",
          image: "https://images.unsplash.com/photo-1545569341-9eb8b30979d9?auto=format&fit=crop&w=900&q=80",
          items: ["竹林小径建议早到，10 点后体验会明显下降。", "岚山不只竹林，天龙寺和渡月桥更值得留时间。", "若坐嵯峨野小火车，提前查班次并预留排队时间。"]
        },
        stops: [
          ["08:00", "JR 到嵯峨岚山", "从京都站出发较顺，到站后步行进入核心区域。"],
          ["08:40", "竹林小径", "先走竹林，再转天龙寺，动线紧凑也更安静。"],
          ["10:00", "天龙寺庭园", "庭园层次很好，适合放慢脚步，不要只在门口打卡。"],
          ["12:30", "渡月桥午餐", "桥边餐厅多，旺季可以错峰到 13 点后。"],
          ["15:00", "嵯峨野小火车或咖啡", "体力好就坐小火车，想轻松就找河边咖啡。"]
        ]
      },
      {
        note: {
          title: "今日重点",
          image: "https://images.unsplash.com/photo-1528360983277-13d401cdc186?auto=format&fit=crop&w=900&q=80",
          items: ["伏见稻荷只爬到半山也很好，不必强行登顶。", "宇治适合下午茶和散步，节奏比市区慢。", "这一天跨区较多，晚餐不要订太早。"]
        },
        stops: [
          ["07:20", "伏见稻荷大社", "千本鸟居清晨最有氛围。爬到四辻附近可俯瞰京都。"],
          ["10:30", "伏见酒藏街", "如果喜欢清酒，可加一段酒藏散步和试饮。"],
          ["13:00", "宇治平等院", "从伏见转往宇治，安排平等院和宇治川。"],
          ["15:00", "抹茶下午茶", "中村藤吉、伊藤久右卫门一类热门店容易排队，留弹性。"],
          ["19:30", "回京都市区晚餐", "回四条或京都站吃饭，减少夜间换乘压力。"]
        ]
      },
      {
        note: {
          title: "今日重点",
          image: "https://images.unsplash.com/photo-1492571350019-22de08371fd3?auto=format&fit=crop&w=900&q=80",
          items: ["最后一天安排市中心，方便寄存行李和补买伴手礼。", "锦市场适合边走边吃，但不要指望它解决完整正餐。", "离开前留足去机场或新干线车站的时间。"]
        },
        stops: [
          ["09:00", "锦市场", "尝豆乳甜甜圈、玉子烧、海鲜小食，边走边吃即可。"],
          ["11:30", "新京极与寺町通", "补买药妆、杂货和伴手礼，雨天也好逛。"],
          ["14:00", "京都御苑或新风馆", "根据天气选择散步或室内休息。"],
          ["16:30", "鸭川收尾", "把最后一点时间留给河边，旅行结束感会很好。"],
          ["18:00", "取行李离开", "从四条或京都站出发，预留换乘和买便当时间。"]
        ]
      }
    ]

const stopImages = {
      "清水寺": "https://images.unsplash.com/photo-1524413840807-0c3cb6fa808d?auto=format&fit=crop&w=520&q=80",
      "二年坂与三年坂": "https://images.unsplash.com/photo-1493780474015-ba834fd0ce2f?auto=format&fit=crop&w=520&q=80",
      "祇园午餐": "https://images.unsplash.com/photo-1617196035154-1e7e6e28b0db?auto=format&fit=crop&w=520&q=80",
      "八坂神社到鸭川": "https://images.unsplash.com/photo-1492571350019-22de08371fd3?auto=format&fit=crop&w=520&q=80",
      "先斗町晚餐": "https://images.unsplash.com/photo-1569050467447-ce54b3bbc37d?auto=format&fit=crop&w=520&q=80",
      "JR 到嵯峨岚山": "https://images.unsplash.com/photo-1526481280693-3bfa7568e0f3?auto=format&fit=crop&w=520&q=80",
      "竹林小径": "https://images.unsplash.com/photo-1545569341-9eb8b30979d9?auto=format&fit=crop&w=520&q=80",
      "天龙寺庭园": "https://images.unsplash.com/photo-1528360983277-13d401cdc186?auto=format&fit=crop&w=520&q=80",
      "渡月桥午餐": "https://images.unsplash.com/photo-1493997181344-712f2f19d87a?auto=format&fit=crop&w=520&q=80",
      "嵯峨野小火车或咖啡": "https://images.unsplash.com/photo-1516483638261-f4dbaf036963?auto=format&fit=crop&w=520&q=80",
      "伏见稻荷大社": "https://images.unsplash.com/photo-1478436127897-769e1b3f0f36?auto=format&fit=crop&w=520&q=80",
      "伏见酒藏街": "https://images.unsplash.com/photo-1528360983277-13d401cdc186?auto=format&fit=crop&w=520&q=80",
      "宇治平等院": "https://images.unsplash.com/photo-1587888637140-849b25d80ef9?auto=format&fit=crop&w=520&q=80",
      "抹茶下午茶": "https://images.unsplash.com/photo-1587888637140-849b25d80ef9?auto=format&fit=crop&w=520&q=80",
      "回京都市区晚餐": "https://images.unsplash.com/photo-1617196035154-1e7e6e28b0db?auto=format&fit=crop&w=520&q=80",
      "锦市场": "https://images.unsplash.com/photo-1569050467447-ce54b3bbc37d?auto=format&fit=crop&w=520&q=80",
      "新京极与寺町通": "https://images.unsplash.com/photo-1492571350019-22de08371fd3?auto=format&fit=crop&w=520&q=80",
      "京都御苑或新风馆": "https://images.unsplash.com/photo-1522383225653-ed111181a951?auto=format&fit=crop&w=520&q=80",
      "鸭川收尾": "https://images.unsplash.com/photo-1493997181344-712f2f19d87a?auto=format&fit=crop&w=520&q=80",
      "取行李离开": "https://images.unsplash.com/photo-1526481280693-3bfa7568e0f3?auto=format&fit=crop&w=520&q=80"
    };

const activeDayIndex = ref(0)
const currentSeason = ref(0)
let seasonTimer

const activeDay = computed(() => days[activeDayIndex.value])

function showSeason(index) {
  currentSeason.value = (index + seasons.length) % seasons.length
}

function startSeasonCarousel() {
  window.clearInterval(seasonTimer)
  seasonTimer = window.setInterval(() => {
    showSeason(currentSeason.value + 1)
  }, 4200)
}

function selectSeason(index) {
  showSeason(index)
  startSeasonCarousel()
}

function getStopImage(title) {
  return stopImages[title] || activeDay.value.note.image
}

onMounted(() => {
  showSeason(0)
  startSeasonCarousel()
})

onBeforeUnmount(() => {
  window.clearInterval(seasonTimer)
})
</script>
