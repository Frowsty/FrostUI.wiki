The `add_int_slider / add_float_slider` function will add a slider to the ui handler, `add_int_slider / add_float_slider` does not return the `FUI_Element*` related to the slider.

`add_int_slider / add_float_slider` has four different implementations, two for each type of slider
```cpp
add_int_slider(
           const std::string& identifier,
           const std::string& text,
           olc::vi2d          position,
           olc::vi2d          size,
           olc::vi2d          range,
           int*               value_holder
          );
add_int_slider(
           const std::string& parent_id,
           const std::string& identifier,
           const std::string& text,
           olc::vi2d          position,
           olc::vi2d          size,
           olc::vi2d          range,
           int*               value_holder
          );

add_float_slider(
           const std::string& identifier,
           const std::string& text,
           olc::vi2d          position,
           olc::vi2d          size,
           olc::vf2d          range,
           float*             value_holder
          );
add_float_slider(
           const std::string& parent_id,
           const std::string& identifier,
           const std::string& text,
           olc::vi2d          position,
           olc::vi2d          size,
           olc::vf2d          range,
           float*             value_holder
          );
```

Example usage for sliders with a parent
```cpp
// create the UI handler
olc::FrostUI ui;

// create a window
ui.create_window("window1", "TITLE HERE", { 10, 10 }, { 300, 200 });

// a int to store the value of our int slider, this variable is automatically updated by the framework so keep this variable active at all time
// if it leaves scope the framework has no value holder to work with
int value_holder;

// create int slider with range 0 - 100 while specifying the parent_id manually
ui.add_int_slider("window1", "int_slider1", "Example Slider", { 10, 10 }, { 100, 20 }, { 0, 100 }, &value_holder);
```

Example usage for standalone slider
```cpp
// a float to store the value of our float slider, this variable is updated automatically by the framework
float value_holer;

// create float slider that does not have a parent
ui.add_float_slider("float_slider1", "Example Slider", { 10, 10 }, { 100, 20 }, { 0.f, 100.f }, &value_holder);
```

We can also access the member functions by making use of `find_element(const std::string& id)`
```cpp
// store the FUI_Element* connected with the slider
auto slider = ui.find_element("float_slider1");

// Set the text color of our slider to white
slider->set_text_color(olc::WHITE);
```

Available member functions for sliders
```cpp
// set the size of the slider
void set_size(olc::vi2d s);

// set the position of the slider
void set_position(olc::vi2d p);

// set the slider text
void set_text(const std::string& txt);

// set the text color of the slider
void set_text_color(olc::Pixel color);

// get the group the slider is apart of
std::string get_group() const;

// set the scaling of the text
void scale_text(olc::vf2d scale);

// will return the position of the slider
const olc::vi2d get_position() const;

// will return the text size of the slider
olc::vi2d get_text_size(olc::PixelGameEngine* pge);

// set the float slider value
void set_slider_value(float value);

// set the int slider value
void set_slider_value(int value);

// get the value of the slider as a float (cast the return value to int if you retrieve value from int slider)
const float get_slider_value() const;
```