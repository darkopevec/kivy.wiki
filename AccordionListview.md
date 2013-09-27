## Summary

A ListView for Accordion Items.

* *author: Noob Saibot*
* *kivy: >= 1.7.1*

## Usage

    To combine the functionality of Accordion, with the display performance of ListView.

## Files

####customaccordion.py
```
#!Python
from kivy.event import EventDispatcher
from kivy.clock import Clock
from kivy.animation import Animation
from kivy.uix.widget import Widget
from kivy.adapters.listadapter import ListAdapter
from kivy.uix.listview import ListItemButton, SelectableView
from kivy.uix.abstractview import AbstractView
from kivy.properties import ObjectProperty, DictProperty, \
        NumericProperty, ListProperty, BooleanProperty, StringProperty, OptionProperty
from kivy.uix.gridlayout import GridLayout
from kivy.uix.stencilview import StencilView
from kivy.lang import Builder
from math import ceil, floor

class AccordionListAdapter(ListAdapter):

    def create_view(self, index):
        '''This is just ListAdapter with last `for` loop changed.
        '''
        item = self.get_data_item(index)
        if item is None:
            return None

        item_args = self.args_converter(index, item)

        item_args['index'] = index

        if self.cls:
            view_instance = self.cls(**item_args)
        else:
            view_instance = Builder.template(self.template, **item_args)

        if self.propagate_selection_to_data:
            # The data item must be a subclass of SelectableDataItem, or must
            # have an is_selected boolean or function, so it has is_selected
            # available.  If is_selected is unavailable on the data item, an
            # exception is raised.
            #
            if isinstance(item, SelectableDataItem):
                if item.is_selected:
                    self.handle_selection(view_instance)
            elif type(item) == dict and 'is_selected' in item:
                if item['is_selected']:
                    self.handle_selection(view_instance)
            elif hasattr(item, 'is_selected'):
                if (inspect.isfunction(item.is_selected)
                        or inspect.ismethod(item.is_selected)):
                    if item.is_selected():
                        self.handle_selection(view_instance)
                else:
                    if item.is_selected:
                        self.handle_selection(view_instance)
            else:
                msg = "ListAdapter: unselectable data item for {0}"
                raise Exception(msg.format(index))

        view_instance.bind(on_release=self.handle_selection)

        for child in view_instance.children:
            if child is view_instance.content_title:
                child.bind(on_release=self.handle_selection)

        return view_instance
    

class AccordionListView(AbstractView, EventDispatcher):
    row_height = NumericProperty(None)
    item_strings = ListProperty([])
    scrolling = BooleanProperty(False)
    _index = NumericProperty(0)
    _sizes = DictProperty({})
    _count = NumericProperty(0)
    _wstart = NumericProperty(0)
    _wend = NumericProperty(None, allownone=True)
    __events__ = ('on_scroll_complete', )

    orientation = OptionProperty('vertical', options=('horizontal', 'vertical'))
    
    def __init__(self, **kwargs):
        if 'adapter' not in kwargs:
            if 'item_strings' not in kwargs:
                list_adapter = ListAdapter(data=[],
                                                 cls=ListItemButton)
            else:
                list_adapter = ListAdapter(data=kwargs['item_strings'],
                                                 cls=ListItemButton)
            kwargs['adapter'] = list_adapter
        super(AccordionListView, self).__init__(**kwargs)    
        self._trigger_populate = Clock.create_trigger(self._spopulate, -1)
        self._trigger_reset_populate = Clock.create_trigger(self._reset_spopulate, -1)

        self.bind(size=self._trigger_populate,
                  pos=self._trigger_populate,
                  adapter=self._trigger_populate,
                  children=self._trigger_populate)

        self.adapter.bind_triggers_to_view(self._trigger_reset_populate)

    def item_strings_changed(self, *args):
        self.adapter.data = self.item_strings

    def _scroll(self, scroll_y):
        if self.row_height is None:
            return
        self._scroll_y = scroll_y
        scroll_y = 1 - min(1, max(scroll_y, 0))
        container = self.container
        mstart = (container.height - self.height) * scroll_y
        mend = mstart + self.height

        # convert distance to index
        rh = self.row_height
        istart = int(ceil(mstart / rh))
        iend = int(floor(mend / rh))

        istart = max(0, istart - 1)
        iend = max(0, iend - 1)

        if istart < self._wstart:
            rstart = max(0, istart - 10)
            self.populate(rstart, iend)
            self._wstart = rstart
            self._wend = iend
        elif iend > self._wend:
            self.populate(istart, iend + 10)
            self._wstart = istart
            self._wend = iend + 10
            
    def select(self, instance):
        for widget in self.container.children:
            if widget == instance:
                continue
            widget.collapse = True
        self._trigger_layout()

    def _spopulate(self, *args):
        self.populate()

    def _reset_spopulate(self, *args):
        self._wend = None
        self.populate()
        # simulate the scroll again, only if we already scrolled before
        # the position might not be the same, mostly because we don't know the
        # size of the new item.
        if hasattr(self, '_scroll_y'):
            self._scroll(self._scroll_y)

    def populate(self, istart=None, iend=None):
        container = self.container
        sizes = self._sizes
        rh = self.row_height

        # ensure we know what we want to show
        if istart is None:
            istart = self._wstart
            iend = self._wend

        # clear the view
        container.clear_widgets()

        # guess only ?
        if iend is not None:

            # fill with a "padding"
            fh = 0
            for x in xrange(istart):
                if x in sizes:
                    fh += sizes[x]
                else:
                    fh += rh
                    #sizes[x] = rh
            container.add_widget(Widget(size_hint_y=None, height=fh))

            # now fill with real item_view
            index = istart
            while index <= iend:
                
                item_view = self.adapter.get_view(index)
                index += 1
                if item_view is None:
                    continue
                item_view.accordion = self
                '''if index not in sizes:
                    sizes[index] = item_view.content_title.height'''
                container.add_widget(item_view)
        else:
            available_height = self.height
            real_height = 0
            index = self._index
            count = 0
            while available_height > 0:
                item_view = self.adapter.get_view(index)
                if item_view is None:
                    break
                item_view.accordion = self
                '''if index not in sizes:
                    sizes[index] = item_view.content_title.height'''
                index += 1
                count += 1
                container.add_widget(item_view)
                available_height -= item_view.content_title.height
                real_height += item_view.content_title.height

            self._count = count

            # extrapolate the full size of the container from the size
            # of view instances in the adapter
            if count:
                container.height = \
                    real_height #/ count * self.adapter.get_count()
                if self.row_height is None:
                    self.row_height = real_height / count

        self._do_layout()
        
    def _do_layout(self, *args):
        children = self.container.children
        w, h = self.container.size
        x, y = self.container.pos
        sizes = self._sizes
        rh = self.row_height

        for index, child in enumerate(children):
            if type(child) is Widget:
                continue
            child_space = child.content_title.height
            display_space = child.content.height
            child_space += display_space * (1 - child.collapse_alpha)
            child.x = x
            child.y = y
            child.orientation = self.orientation
            child.width = w
            child.height = child_space
            child.content.y = y - child.content_title.height
            y += child_space
            sizes[child.index] = child_space

        ch = sum(sizes.itervalues())
        self.container.height = ch + rh
        self.row_height = ch/len(sizes)

    def scroll_to(self, index=0):
        if not self.scrolling:
            self.scrolling = True
            self._index = index
            self.populate()
            self.dispatch('on_scroll_complete')

    def on_scroll_complete(self, *args):
        self.scrolling = False

class AccordionListItem(SelectableView, StencilView, GridLayout):
    index = NumericProperty(-1)
    cols = NumericProperty(1)
    is_selected = BooleanProperty(False)

    title = StringProperty('')
    
    collapse_alpha = NumericProperty(1.)
    accordion = ObjectProperty(None)
    background_normal = StringProperty('atlas://data/images/defaulttheme/button')
    background_disabled_normal = StringProperty('atlas://data/images/defaulttheme/button_disabled')
    background_selected = StringProperty('atlas://data/images/defaulttheme/button_pressed')
    background_disabled_selected = StringProperty('atlas://data/images/defaulttheme/button_disabled_pressed')
    orientation = OptionProperty('vertical', options=('horizontal', 'vertical'))
    content = ObjectProperty(None)
    content_args = DictProperty({})
    content_title = ObjectProperty(None)
    anim_duration = NumericProperty(.25)
    anim_func = ObjectProperty('out_expo')
    
    
    def __init__(self, **kwargs):
        super(AccordionListItem, self).__init__(**kwargs)
        self._anim_collapse = None
        content = kwargs['content']; content_args = kwargs['content_args']
        self.content = content(**content_args)
        self.content.size_hint_y = None
        self.add_widget(self.content)
        self.content_title.height = kwargs['title_height']

    def select(self, *args):
        '''The list item is responsible for updating the display for
        being selected, if desired.
        '''
        self._anim_collapse = None
        if self._anim_collapse:
            self._anim_collapse.stop()
            self._anim_collapse = None
        self._anim_collapse = Animation(
                collapse_alpha=0.,
                t=self.anim_func,
                d=self.anim_duration).start(self)

    def deselect(self, *args):
        '''The list item is responsible for updating the display for
        being unselected, if desired.
        '''
        if self._anim_collapse:
            self._anim_collapse.stop()
            self._anim_collapse = None
        self._anim_collapse = Animation(
                collapse_alpha=1.,
                t=self.anim_func,
                d=self.anim_duration).start(self)

    def on_collapse_alpha(self, instance, *largs):
        self.accordion._do_layout()

    def on_touch_down(self, touch):
        if self.content_title.collide_point(*touch.pos):
            return self.content_title.on_touch_down(touch)
        else:
            return self.content.on_touch_down(touch)

Builder.load_string('''
#:import ListItemButton kivy.uix.listview.ListItemButton

<AccordionListView>:
    container: container
    ScrollView:
        pos: root.pos
        on_scroll_y: root._scroll(args[1])
        do_scroll_x: False
        GridLayout:
            cols: 1
            id: container
            size_hint_y: None
    
<AccordionListItemTitle@ListItemButton>:
    size_hint_y: None
    pos: self.parent.pos
    background_normal: self.background_normal
    background_selected: self.background_selected
    is_selected: self.is_selected
    select: self.select
    deselect: self.deselect
    canvas.before:
        Color:
            rgb: 1, 1, 1
        BorderImage:
            source:
                self.background_normal \
                if not self.is_selected \
                else self.background_selected
            pos: self.pos
            size: self.size
        PushMatrix
        Translate:
            xy: self.center_x, self.center_y
        Rotate:
            angle: 0
            axis: 0, 0, 1
        Translate:
            xy: -self.center_x, -self.center_y
    canvas.after:
        PopMatrix

<AccordionListItem>:
    size_hint_y: None
    content_title: content_title
    title: self.title
    is_selected: self.is_selected
    AccordionListItemTitle:
        id: content_title
        text: root.title
        width: self.width
        is_selected: self.is_selected
        select: root.select
        deselect: root.deselect
''')

```

####customaccordionexample.py
```
#!Python
from kivy.properties import ListProperty
from kivy.uix.modalview import ModalView
from kivy.uix.button import Button
from kivy.lang import Builder
from kivy.app import App

class MyButton(Button):
    def __init__(self, **kwargs):
        super(MyButton, self).__init__(**kwargs)
        self.height = kwargs['height']

class ListViewer(ModalView):
    data = ListProperty([{'title': str(i),
                          'is_selected': False} for i in xrange(20)])
    def my_args_converter(self, row_index, an_obj):
        dict = {'title': an_obj['title'],
                'is_selected': an_obj['is_selected'],
                'size_hint_y': None,
                'title_height': 25,#Required
                'content': MyButton,#Required
                'content_args': {'height': 200}}#Required
        return dict

class TestApp(App):
    def build(self):
        app = ListViewer()
        return app


Builder.load_string("""
#:import AccordionListView customaccordion
#:import AccordionListAdapter customaccordion.AccordionListAdapter
#:import AccordionListItem customaccordion.AccordionListItem

<ListViewer>:
    orientation: 'vertical'
    size_hint: .5, .5
    pos_hint: {'center_x': .5, 'center_y': .5}
    AccordionListView:
        orientation: 'vertical'
        pos_hint: {'center_x': .5, 'center_y': .5}
        selection_mode: 'single'
        size_hint: .5, .7
        adapter:
            AccordionListAdapter(
            data=root.data,
            args_converter = root.my_args_converter,
            cls=AccordionListItem)


<MyButton@Button>:
    font_size: 12
    text: 'Insert Content Here'
""")

if __name__ == '__main__':
    TestApp().run()
```