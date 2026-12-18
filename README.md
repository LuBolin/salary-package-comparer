# Compensation Package Comparer / 薪酬方案比较器

A bilingual, browser-only calculator for comparing Singapore and Shanghai compensation packages. It separates recurring monthly cash from the year-end bonus and estimates income tax, CPF, Shanghai social insurance, 住房公积金, living costs, allowances, and employer contributions.

用于比较新加坡与上海薪酬方案的中英双语浏览器工具。它将每月固定工资与税后年终奖分开显示，并估算个人所得税、CPF、上海社保、住房公积金、生活成本、公司补贴与公司缴纳。

## Use it / 使用方法

Open [`index.html`](./index.html) directly in a modern browser. There is no build step and no server requirement.

直接使用现代浏览器打开 [`index.html`](./index.html)，无需安装依赖或运行构建命令。

- Add, duplicate, remove, and reorder offers.
- Compare results in SGD or CNY with a configurable exchange rate and percentage baseline.
- SGD → CNY refreshes when the page opens, using the latest published daily rate from [Frankfurter](https://frankfurter.dev/) and showing its rate date. Fetched rates are rounded to two decimal places for display and comparisons. This is a reference rate, not an intraday trading quote or a bank's conversion rate. You can type a manual rate or import one; an in-flight request will not overwrite it. Reloading fetches the latest rate again. If the request fails or exceeds eight seconds, the current saved rate remains in use, or 5.30 on a first visit. Automatic updates affect currency comparisons only, not native-currency salary or tax calculations.
- 页面打开时会自动从[Frankfurter](https://frankfurter.dev/)获取最新公布的SGD兑CNY每日参考汇率，并显示汇率日期。获取的汇率四舍五入至小数点后两位，用于显示及比较。这不是实时交易报价或银行实际兑换价。手动输入或导入汇率后，尚未完成的请求不会覆盖它；重新打开页面会再次获取最新汇率。请求失败或超过8秒时保留当前已保存汇率，首次使用则保留5.30。汇率只影响跨币种比较，不改变原币种工资及税额。
- The default comparison is **Cash after costs + housing savings**. It adds Singapore OA deposits or China's employee and employer 住房公积金 deposits to cash after tax, employee contributions, living costs and allowances. Enter realistic costs for each city.
- The **Compare matching benefits** overview separates annual cash, housing, personal retirement-account deposits and personal healthcare-account deposits. Both offers use the selected display currency. Future lifetime pension payments are a separate column, never added to today's pay or deposits.
- CPF is split automatically into **housing OA**, **retirement SA/RA**, and **healthcare MediSave**, using the selected current age band. The card shows each amount and its percentage of total CPF. Changing the age band loads its standard 2026 employee and employer rates; manual contribution-rate overrides remain available. The age band is separate from retirement projection ages.
- Chart options compare housing deposits, personal retirement deposits or healthcare deposits separately. The retirement-deposit view does not capture China's pooled basic pension. Use **Lifetime pension / year** to compare CPF LIFE against Shanghai's basic plus individual-account pension. Singapore's optional excess-OA spending plan stays in its detailed card and is excluded from this lifetime comparison.
- Cash-only options remain available. The chart shows the annual difference from your selected baseline; cash views also show the difference divided by 12. There is no overall best-offer recommendation.
- 默认比较**扣除成本后现金＋住房储蓄**，新加坡只加OA，中国加个人及公司的住房公积金。总览用同一币种分列现金、住房、退休个人账户缴纳额及医疗个人账户缴纳额。CPF按当前年龄段自动拆分并显示比例，无需自行选择计入比较的百分比。**年度终身养老金**单独比较CPF LIFE与中国基础养老金加个人账户养老金；新加坡OA逐步提取计划仍在方案详情中单独显示。
- The bonus is assumed paid in full. Set total months of pay to 12 to check how each offer looks without a bonus.
- For Singapore offers, turn off **Singapore citizen / PR** for a foreign employee who is not a permanent resident. Both employee and employer CPF become zero, including CPF tax relief. Tax residency is a separate choice. Older saves keep CPF enabled.
- 新加坡方案中，非新加坡永久居民的外籍员工请关闭**新加坡公民／永久居民（PR）**。个人和公司CPF缴纳及相关CPF税务减免均归零；税务居民身份另行选择。旧存档默认保留CPF。
- For a Shanghai offer, turn on **Tax relief for foreign employees** to compare [one annual election](https://shanghai.chinatax.gov.cn/zcfw/zcfgk/grsds/202308/t468458.html) at a time. Enter rent and meals in CNY per month. The calculator uses 12 months and saves annual totals. Follow the units shown for [eight exempt allowances](https://fgk.chinatax.gov.cn/zcfgk/c100012/c5199061/content.html) already in gross pay or [seven special additional deductions](https://shanxi.chinatax.gov.cn/web/detail/sx-11400-548-1816078) after limits and sharing. The calculator assumes you qualify and keeps both sets of entries. Count each amount once. Rent and home loan interest are mutually exclusive under the [housing rules](https://www.chinatax.gov.cn/chinatax/n810219/n810744/n3752930/n3752974/c3963375/content.html). The estimate changes income tax only. Older offers default to off.
- 上海方案可开启**外籍人员免税政策**。符合居民个人条件的外籍人员每个纳税年度只能选择一种方式。住房补贴、伙食补贴和住房租金按月填写，按12个月折算并保存全年金额。其余项目按标注的单位填写。住房贷款利息和住房租金只能选一项。两组金额都会保存，仅所选组影响个税。请勿重复计入公司补贴或其他扣除。旧方案默认关闭。
- Under Living costs & allowances, enter One-time expenses / year for travel or other annual spending. Use each offer's currency. The amount is counted once in annual living costs and reduces cash after costs and total value. Older saves and imports default to zero.
- 在生活成本与公司补贴中，填写每年一次性支出，例如旅行费用。使用各方案的原币种；该金额每年只计入生活成本一次，并减少扣除成本后的现金与总价值。旧存档和导入数据默认此项为零。
- Data is saved only in browser `localStorage`; JSON export/import makes it portable.
- Use the EN/中文 switch to change the complete interface and assumptions.

## Default model / 默认模型

The main combined view always compares **cash after costs plus housing deposits**. It uses OA for Singapore and 住房公积金 for Shanghai. Full CPF is never compared against only China's housing fund. Housing funds have spending restrictions and are not unrestricted cash.

Under the [2026 CPF allocation table](https://www.cpf.gov.sg/content/dam/web/employer/employer-obligations/documents/CPFAllocationRatesfromJanuary2026.pdf), age 35 and below allocates 62.17% of total employee and employer CPF contributions to OA, 16.21% to SA, and 21.62% to MediSave. S$37,740 of CPF therefore splits into about S$23,463 housing, S$6,118 retirement and S$8,159 healthcare deposits. The percentages change with age. This is the standard split before retirement-sum redirects. OA also has other permitted uses; money spent on housing cannot also fund retirement.

Shanghai's housing fund includes both employee and employer deposits. Its pension personal account receives 8% of the social contribution base, while the medical personal account receives the employee's 2%. Employer social premiums fund pooled benefits, rather than these personal accounts. The remaining social premiums are shown separately as pooled pension and other insurance, never added to cash or housing. See the [Shanghai medical-account rules for 2026](https://ybj.sh.gov.cn/gfxwj/20260630/dbe0d00f57084f95925e6c6df2f0e15a.html) and the [reform explanation separating employee deposits from employer pooled funding](https://ybj.sh.gov.cn/ybdt/20230707/b5f6faf9df6a4dee8690ad806fa38c9f.html). For a nonzero custom employee social rate below 10%, the personal-account split is unspecified and shown as **Not estimated**. A zero employee rate gives zero personal deposits. Cash and housing calculations remain available.

Retirement and healthcare columns compare personal-account deposits only. They do not value all pension or medical coverage. China's pooled basic pension appears in the separate lifetime pension estimate. Medical reimbursement rules and eligibility differ between the two countries.

合计视图固定比较扣除成本后的现金加住房储蓄，新加坡OA对比中国住房公积金。CPF自动拆分住房、退休及医疗；中国养老个人账户按社保基数8%、医保个人账户按2%估算，公司社保缴费属于统筹保障。个人账户缴纳额不代表全部养老或医疗福利。若自定义个人社保比例大于0但低于10%，无法确定标准拆分，显示“未估算”；现金及住房比较不受影响。

Existing offers and exports remain compatible. Current age bands, salary, costs, retirement assumptions and manual rate overrides survive saving and import. Old all-CPF/OA/custom comparison preferences are ignored, so they cannot mix unlike accounts. Legacy `account` chart selections map to housing deposits; unknown or removed metrics use cash plus housing. Valid saved cash-only selections remain available. Older saves retain the age-35-and-below assumption. New expense fields default to zero, and existing pension balances or past China service are not invented.

## Retirement illustration / 退休测算

Working years and pension start age are separate. New projections default to working from 25 to 50, with CPF LIFE starting at 65 and Shanghai pension at an assumed 63. Contributions stop at 50. Singapore's excess-OA spending starts when work stops or at 55, whichever is later, and defaults to ending at 80. Before that spending starts, other savings or income are needed. These ages do not establish legal pension eligibility. Pay, wage bases and current rules stay fixed. There is no inflation adjustment. Cash saved from salary, China's housing fund, medical accounts and future policy changes are excluded. Retirement income never includes salary or new annual fund deposits.

- Singapore projects contributions using [2026 standard rates by age](https://www.cpf.gov.sg/content/dam/web/employer/employer-obligations/documents/CPFcontributionratesfrom1Jan2026.pdf) and [account allocations](https://www.cpf.gov.sg/content/dam/web/employer/employer-obligations/documents/CPFAllocationRatesfromJanuary2026.pdf), independently of current payroll rate overrides. SA/RA retirement savings default to **4% annual interest**, with the rate editable. Optional retained OA deposits earn **2.5%** before use. Starting savings are treated as unused SA/RA savings. OA retention defaults to 0%, assuming housing use; MediSave is excluded. The [published base rates](https://www.cpf.gov.sg/service/article/what-are-the-cpf-interest-rates) give a blended 3.06745%, about **3.1%**, on new contributions at age 35 and below. This whole-CPF average is explanatory. Balance projections exclude extra-interest bonuses; CPF LIFE uses the published payout examples.
- From 55, the model voluntarily funds RA with available retirement savings up to the [2026 Enhanced Retirement Sum of S$440,800](https://www.cpf.gov.sg/service/article/what-is-the-current-enhanced-retirement-sum), kept fixed as an editable scenario assumption. It does not invent a cash top-up if savings are insufficient. Later selected retirement deposits fill remaining funding room; excess stays outside RA. [RA interest generally does not consume funding room](https://www.cpf.gov.sg/service/article/what-is-the-maximum-amount-of-top-ups-i-can-receive), so the RA balance can exceed the funding limit. Existing balances when starting at 55 or later are treated as funding, without reconstructing past interest. This is an annual illustration with end-year contributions. The **RA pot is never divided by a chosen lifespan**.
- The two OA choices apply only to excess savings after funding RA. The amount available is shown beside the choices. If no excess remains, both choices give the same income; the note also flags the default 0% OA retention assumption. **Withdraw as cash** divides the excess at spending start by the years to the selected end age, assuming no further return. **Keep in OA and withdraw gradually** calculates a level annual withdrawal at 2.5% interest, so the remaining OA balance reaches zero at the selected end age. Spending begins at the later of age 55 and stopping work. These are annual, end-year withdrawal approximations, not an automatic CPF service. The detailed card shows CPF LIFE plus OA spending during their overlapping period, OA spending before CPF LIFE, the remaining cash or OA balance at pension start, and CPF LIFE alone after OA spending ends. The overview chart and table compare CPF LIFE alone against China's lifetime pension, excluding finite OA withdrawals. The age must exceed pension start age and cannot exceed 120. The default is 80. China is unchanged and does not use this life expectancy.
- **Automatic reference estimate** is the CPF default. It interpolates the [published male Standard Plan age-55 examples](https://www.cpf.gov.sg/service/article/how-much-cpf-payouts-can-i-get-every-month), converting projected RA capital to an age-55 equivalent at the reference 4% base rate, then interpolating payout ages 65–70. Thus S$440,800 funded at 55 with 4% growth reproduces the published S$3,440 monthly reference at 65. This freezes the reference relationship; it is not the actuarial CPF LIFE formula or a personal quote. No extrapolation is made outside the table. Zero capital gives zero CPF LIFE income. OA spending is added separately and does not affect CPF LIFE.
- **Custom monthly estimate** is optional. Selecting it prefills the automatic reference amount and allows editing. The CPF LIFE component is the monthly amount multiplied by 12; selected OA spending is added separately. Use the [official planner](https://www.cpf.gov.sg/member/retirement-income/about-cpf-planner-retirement-income) for a personal quote. Changing relevant salary or retirement inputs returns to automatic mode, avoiding stale custom payouts. Changing only the OA choice or end age keeps the custom CPF LIFE amount.
- Shanghai uses the [basic plus individual-account pension formula](https://rsj.sh.gov.cn/tyljjfbf_17557/20260911/t0035_1443672.html). The basic component is average monthly wage × (1 + average contribution index) ÷ 2 × service years × 1%, multiplied by 12. The individual component is the projected account balance divided by the [age-based monthly divisor](https://rsj.sh.gov.cn/tshbx_17729/20220117/t0035_1405188.html), multiplied by 12. New individual-account deposits use 8% of the social base, capped by the entered employee social rate. Employer premiums are not deposited into that account. Eligible pension payments [continue for life, including the individual-account component after its balance is exhausted](https://rsj.sh.gov.cn/trdhy_17355/20211015/t0035_1403121.html). Personal life expectancy changes the number of years paid, not the annual estimate; the statutory divisor is not a payment deadline. Future pension adjustments remain excluded.
- Shanghai defaults to work ages 25–50, payout age 63, no past service or balance, average monthly wage CNY 12,577 and **1.5% annual personal-account interest**. The editable rate uses the [published 2025 employee pension account rate](https://www.fcgs.gov.cn/ggfw/zxbs/shbz/wyk/cbdj/t26140285.shtml) as a simple future assumption, not a guaranteed rate. Only working years count as new service; interest continues after work stops. The [minimum service requirement](https://rsj.sh.gov.cn/tyljlqtj_17556/20240205/t0035_1421093.html) rises from 15 years through 2029 by half a year annually from 2030, reaching 20 years in 2039. The default 25-year career meets this minimum service requirement. The account balance is still shown, not discarded or treated as zero. Existing service, its average wage index and the account balance can be entered. Shanghai eligibility, benefit location and retirement age require confirmation; transitional pensions and later pension increases are excluded.

默认25至50岁工作并缴费，养老金领取年龄另设，新加坡65岁、上海63岁。新加坡SA／RA默认年利率4%，留存OA按2.5%计息；综合基础利率约3.1%仅作说明。55岁起，可用退休储蓄按2026年ERS上限S$440,800存入RA，不虚构额外现金补足。RA自身利息不占用存入额度。剩余资金可选一次取出并平均分摊，或留在OA按2.5%计息、逐步提取。支出从停止工作或55岁中较晚者开始，默认用至80岁，CPF LIFE仍单独终身发放。详情显示养老金开始后至OA结束年龄的合计年度金额，之前的OA支出及之后的CPF LIFE另注明。总览仅比较终身养老金，不计入有限期OA提取。中国个人账户默认年利率1.5%，基础养老金另算，不受此寿命输入影响。不调整通胀，默认25年工作满足未来中国20年最低缴费年限，实际领取仍须符合相应资格。

Existing saved projections and imports keep pay, costs, work periods, balances, CPF choices and custom monthly payouts. Old after-inflation growth assumptions are replaced once by the new 4% / 1.5% annual-interest defaults, and the old inflation field is removed. The old default S$220,400 RA target migrates to S$440,800 when no OA choice has yet been saved. Other existing limit overrides are preserved; after migration all explicit limit choices survive saving. OA choice and end age are saved, exported, imported, and duplicated per offer. **Use 25–50 projection defaults** resets retirement assumptions and the OA choice without changing salary, tax, current CPF age band or living costs. All financial inputs have defaults; notes remain optional. Older blank CPF payout fields select automatic mode.

CPF applies to citizens and permanent residents, with rates depending on age and PR status. See the [CPF Board's exemption rules](https://www.cpf.gov.sg/service/article/who-is-exempted-from-receiving-cpf-contributions). Adjust the existing rate overrides for a first- or second-year PR.

The included fictional examples demonstrate the calculator without representing a real person or offer:

- Singapore: citizen CPF and resident income tax, using the published 2026 CPF ceilings.
- Shanghai: China-local employment, resident IIT, Shanghai social-insurance bases, and an editable standard housing-fund rate.

内置方案仅为虚构示例，并不代表任何真实个人或offer。新加坡方案采用公民CPF与居民个人所得税；上海方案采用中国境内劳动合同、居民个税、上海社保基数和可调整的标准住房公积金比例。

All rates, ceilings, bonus eligibility, deductions, costs, and allowances can be changed per offer. Official sources and important limitations are linked inside the dashboard.

## Privacy / 隐私

The app has no analytics, backend, or cookies. On page load, it requests only the public SGD/CNY exchange rate from `https://api.frankfurter.dev/v2/rate/sgd/cny`, with credentials and the referring page omitted. No salary, offer, cost, or retirement inputs are sent to the provider. Offer data stays in the browser unless the user explicitly exports a JSON file.

本工具没有统计分析、后端服务或Cookie。页面打开时仅请求Frankfurter的公开SGD/CNY汇率，不附带凭据或来源页面。工资、薪酬方案、生活成本及退休输入均不会发送给汇率提供方。除非用户主动导出JSON文件，否则薪酬数据只保存在本地浏览器中。

## Accuracy

This is an offer-comparison estimate, not tax, legal, or financial advice. Payroll withholding, tax residence, foreign-worker participation, bonus qualification, relief eligibility, and employer policy can change the real result. Confirm material assumptions with the employer or relevant authority.

本工具仅供比较offer，并非税务、法律或理财建议。实际结果可能受工资代扣、税务居民身份、外籍员工参保、年终奖资格、扣除资格和公司政策影响。

## Contributing

Keep changes dependency-free where practical, cite primary official sources for policy updates, and preserve the runnable checks in `selfTest()`.

## License

[MIT](./LICENSE)
