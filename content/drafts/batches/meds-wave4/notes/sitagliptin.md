# sitagliptin
- NHS pages differ on pancreatitis: https://www.nhs.uk/medicines/sitagliptin/ says call 999; https://www.nhs.uk/medicines/sitagliptin/side-effects-of-sitagliptin/ says "Call your doctor or call 111 straight away". Both are stated on the page. Reviewer to re-check.
- Merge blocker: content/products.json `janumet` has ingredient {"name": "Sitagliptin"}; the compiler requires the id "sitagliptin" once this page exists (tested in a temp copy: that change makes the build pass).
- Linagliptin's file patches the dpp-4-inhibitors class defined here, so merge both together.
