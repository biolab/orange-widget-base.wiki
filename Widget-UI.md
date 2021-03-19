Following the merge and release of https://github.com/biolab/orange-widget-base/pull/130, widgets will look a bit different.

## Style Guidelines
Up until now, when making a widget, you'd make a list of controls, slap a box on it, and put it in self.controlArea. We've now made some effort to establish visual consistency between widgets, adhering to the following guidelines as closely as possible. Herein, box refers to a group of controls, and frame refers to the use of the `box=None` kwarg in the orangewidget.gui library.

- if a box has a single labelled control, move the control's label into the box's label
- if a box of controls only has controls of one type (e.g., a list of checkboxes), don't put a frame on it (`gui.button(..., box=None)`)
- if a box of controls has mixed controls (e.g., four comboboxes and a checkbox), put a frame on it, and give it a descriptive name (`gui.hBox(..., box='Good name')`)
- don't use frames without names (avoid `gui.hBox(..., box=True)`); these render weird on Mac and some Linux window managers

###### 🟢 Correct

<p align="left">
<img width=340 alt="Screenshot 2021-02-19 at 01 12 31" src="https://user-images.githubusercontent.com/24586651/108442913-c9e2d100-724f-11eb-99fe-383e4ad833e6.png">
<img width="500" alt="Screenshot 2021-03-19 at 11 44 48" src="https://user-images.githubusercontent.com/24586651/111775326-84dea880-88a8-11eb-83cd-fce50e6d62e6.png">
</p>

###### 🛑 Wrong

<p align="left">
<img width=340 alt="Screenshot 2021-02-19 at 01 13 22" src="https://user-images.githubusercontent.com/24586651/108442911-c8b1a400-724f-11eb-9650-ff12a6b6e021.png">
<img width=340 alt="Screenshot 2021-02-19 at 01 10 24" src="https://user-images.githubusercontent.com/24586651/108442916-ca7b6780-724f-11eb-931d-d33cb30e3e28.png">
</p>

When making boxes of controls, if possible, don't mix control types. It makes margins/spacing on macOS not look as nice.

For a better understanding of macOS rendering, see https://doc.qt.io/archives/qq/qq23-layouts.html. TL;DR: macOS adjusts spacing and margin between elements depending on their type and positioning. A complex control (e.g., labeled combobox) is implemented as a horizontal box. Because its understanding of control types is opaque, it uses a large margin, even though a label or a combobox margin would be smaller.

## Refactoring to self.buttonsArea
Widgets which don't show visualizations put all of their controls into self.controlArea. You might notice an increased bottom margin, like so:
###### Before release | After release
<p float="left">
<img width="220" alt="Screenshot 2021-02-18 at 22 30 04" src="https://user-images.githubusercontent.com/24586651/108430216-ee7f7e80-7238-11eb-9c51-a490e8e1d542.png">
<img width="220" alt="Screenshot 2021-02-18 at 22 30 51" src="https://user-images.githubusercontent.com/24586651/108430248-f9d2aa00-7238-11eb-8594-0fa2c59f0194.png">
</p>

That's because, at the bottom, there's now a buttonsArea.

<img width="220" alt="boxes" src="https://user-images.githubusercontent.com/24586651/108431107-54b8d100-723a-11eb-9a96-6ac95277994e.png">

This separation of self.controlArea and self.buttonsArea allows us to implement scrolling in widgets with a main area, while always showing the tools:

<img width="600" alt="Screenshot 2021-02-18 at 22 52 03" src="https://user-images.githubusercontent.com/24586651/108432449-4a97d200-723c-11eb-9d40-08865eb065d0.png">

self.buttonsArea also has a some left and right margin, so the controls at the bottom are nicer aligned:

###### 🟢 table in self.controlArea, buttons in self.buttonsArea
<img width="600" alt="Screenshot 2021-02-18 at 22 57 52" src="https://user-images.githubusercontent.com/24586651/108432720-c003a280-723c-11eb-8edf-646a512557a3.png">

###### 🛑 all in self.controlArea
<img width="600" alt="Screenshot 2021-02-18 at 22 57 47" src="https://user-images.githubusercontent.com/24586651/108432723-c134cf80-723c-11eb-9974-6e3ac9ca579c.png">

To fix up Yahoo Finance, we have to move the Download button to self.buttonsArea.

<img width="965" alt="Screenshot 2021-02-18 at 22 45 29" src="https://user-images.githubusercontent.com/24586651/108431612-03f5a800-723b-11eb-97b9-19dbe020fba1.png">

###### 🛑 Before our change | 🟢 After our change
<p float="left">
<img width="220" alt="Screenshot 2021-02-18 at 22 30 51" src="https://user-images.githubusercontent.com/24586651/108430248-f9d2aa00-7238-11eb-8594-0fa2c59f0194.png">
<img width="220" alt="Screenshot 2021-02-18 at 22 42 41" src="https://user-images.githubusercontent.com/24586651/108431336-a2cdd480-723a-11eb-8371-ded32bf52b7b.png">
</p>

Most of the changes needed to accommodate the new orange-widget-base will be as simple as this. For most widgets, you just move the auto_commit checkbox/button into the buttonsArea.

## Protips

Unless you're a PyQt wizard, if you're setting custom spacings/margins, or setting magic kwargs like `addSpaceBefore=True`, you're probably doing something wrong. Keep it simple with the `gui` package. This comes with the bonus of your code being much more likely to not need future maintenance in case of deprecations/changes in behavior.

self.buttonsArea is horizontal by default. If you want a vertical self.buttonsArea, set `buttons_area_orientation = Qt.Vertical`.

We enable self.buttonsArea by default to encourage a visual standard across widgets. But some widgets don't need a self.buttonsArea. In this case, set the module level variable `buttons_area_orientation = None`.

###### The Predictions widget sets `buttons_area_orientation = None`
<img width="738" alt="Screenshot 2021-02-19 at 23 03 56" src="https://user-images.githubusercontent.com/24586651/108570864-c1010680-7306-11eb-86d1-3e9b1d2a6820.png">

Lastly, if you mix control types, set the `Qt.WA_LayoutUsesWidgetRect` attribute on elements in the box. It only makes a difference on Mac, when using complex controls. Notice the horizontal misalignment of the checkbox:

###### 🛑 Without the attribute | 🟢 With the attribute

<p float="left">
<img width="394" alt="Screenshot 2021-02-26 at 09 37 30" src="https://user-images.githubusercontent.com/24586651/109283579-dac6b000-7816-11eb-9daf-d04fb4803deb.png">
<img width="394" alt="Screenshot 2021-02-26 at 09 38 25" src="https://user-images.githubusercontent.com/24586651/109283567-d7cbbf80-7816-11eb-9704-9af5e576f5a8.png">
</p>

See https://doc.qt.io/archives/qq/qq23-layouts.html for more details on MacStyle in Qt.