# SMB ERP Reliability Toolkit

[![DOI](https://zenodo.org/badge/github/1515759918.svg)](https://doi.org/10.5281/zenodo.25734052)

A free set of ten tools that help a small or mid-sized manufacturer or distributor get an SAP Business One implementation live on scope and keep it working.

It covers the points where SMB projects most often fail: readiness, gaps nobody wrote a requirement for, master data, interfaces, testing, cutover, and the first 90 days after go-live.

**Version 1.0** · Released 8 December 2026 · [CC BY 4.0](#license)

---

## Who it is for

U.S. manufacturers and distributors with roughly 20 to 500 employees, the SAP partners and independent consultants who serve them, and NIST Manufacturing Extension Partnership (MEP) centers that advise small manufacturers on ERP.

It assumes SAP Business One, but most tools apply to any SMB ERP.

## Where it comes from

Each tool is drawn from live projects: ten end-to-end SAP Business One implementations in East Africa, including a scoped version upgrade for a multinational's regional subsidiary and a 16,000-SKU master-data standardization for a pharmacy chain, and a 2025–2026 supply-chain implementation at a U.S. manufacturer that had not reached go-live with two earlier partners.

No client-confidential data appears anywhere in this repository. All examples are generalized.

## The ten tools

| # | Tool | When you use it | Download |
|---|------|-----------------|----------|
| 1 | Go-live readiness scorecard | From 12 weeks before go-live | [`tool-01`](Templates/tool-01-readiness-scorecard.xlsx) |
| 2 | Gap register and build/buy/configure decision | From the first workshop to the end | [`tool-02`](Templates/tool-02-gap-register.xlsx) |
| 3 | Master-data cleansing template | During build and testing | [`tool-03`](Templates/tool-03-master-data-cleansing.xlsx) |
| 4 | ERP-to-MES/WMS/CMMS interface control sheet | During build and testing | [`tool-04`](Templates/tool-04-interface-control-sheet.xlsx) |
| 5 | Supply-chain UAT scenario library | During testing | [`tool-05`](Templates/tool-05-uat-scenario-library.xlsx) |
| 6 | Go-live cutover gates and opening-balance checklist | The four weeks around cutover | [`tool-06`](Templates/tool-06-cutover-gates.xlsx) |
| 7 | Post-go-live stabilization dashboard | 90 days after go-live | [`tool-07`](Templates/tool-07-stabilization-dashboard.xlsx) |
| 8 | What-broke log and build retrospective | Throughout, closed at the end | [`tool-08`](Templates/tool-08-what-broke-log.xlsx) |
| 9 | Rescue baseline for a stalled implementation | When a project has already failed once | [`tool-09`](Templates/tool-09-rescue-baseline.xlsx) |
| 10 | Version-upgrade impact checklist | For an upgrade rather than a new build | [`tool-10`](Templates/tool-10-upgrade-impact-checklist.xlsx) |

## How to use it

Start with the **readiness scorecard (Tool 1)** about 12 weeks before the planned go-live. Open a **gap register (Tool 2)** at the first workshop and keep it to the end. **Tools 3 to 6** run in parallel during build and testing. **Tool 7** runs for 90 days after go-live, and **Tool 8** closes the project.

If a project is already stalled or has failed once, start with the **rescue baseline (Tool 9)**. For a version upgrade rather than a new implementation, use **Tool 10**.

The full toolkit document explains the reasoning behind each tool. The spreadsheets in `Templates/` are the working copies — they carry the dropdowns, scoring formulas and checks described in the document.

## Tell us how you used it

The toolkit improves only when the teams who use it report back.

If you use any tool on a project, **[open an issue](../../issues/new)** with your type of organization (SMB, SAP partner, consultant, MEP center, university), the tools you used, the project size, and one result or one problem. Organizations can be named or kept anonymous, as you prefer.

If you would rather not use GitHub, message the author through her [SAP Community profile](https://profile.sap.com/u/pascale_mwavaga).

## Related writing

The reasoning behind several of these tools is set out in a four-part case series on the SAP Community:

1. [The SAP B1 Barcode Gap: Why a Missing Label at Goods Receipt Is a Supply Chain Problem](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/the-sap-b1-barcode-gap-why-a-missing-label-at-goods-receipt-is-a-supply/ba-p/14512709)
2. [Build, Buy, or Configure? Closing an ERP Gap Without Adding a Vendor](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/build-buy-or-configure-closing-an-erp-gap-without-adding-a-vendor-part-2/ba-p/14515906)
3. [What Actually Broke: Problems From a GRPO Label Build](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/what-actually-broke-problems-from-a-grpo-label-build-part-3/ba-p/14532349)
4. [From One Label to a Repeatable Pattern: What SMBs Can Take From This](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/from-one-label-to-a-repeatable-pattern-what-smbs-can-take-from-this-part-4/ba-p/14536440)

## Citation

Please credit the toolkit if you use or adapt it:

> Mwavaga, P. K. (2026). *SMB ERP Reliability Toolkit* (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25734052

That DOI always resolves to the most recent version. To cite version 1.0 specifically — for instance if your work was built against it — use `10.5281/zenodo.25734053` instead.

GitHub will also generate a formatted citation from `CITATION.cff` — use the **Cite this repository** button in the sidebar.

## License

Free to use, copy and adapt under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit "SMB ERP Reliability Toolkit, P. K. Mwavaga".
