## List of Elements   

### DiagramElement
* Attributes:-  
* 0.1 String : Title
* 0.2 Vector2 : Size
* 0.3 Vector2 : StartLocation
* 0.4 int : id

###  Label
> Attributes
* 1.1 String : Label title (default: '')
* 1.2 Float[-180,180] : Label display angle (default: 0)
* 1.3 Vector2 : Location (default:(0,0)

> HTML Attribute
* label
* label_angle
* pos

> Ref HTML Attribute
* label_attr = label_angle;label_x;point_y;label
* short_label_attr = label


###  Point
> Attributes
* 1.1 String : Label title (default: '')
* 1.2 Float[-180,180] : Label display angle (default: -90)
* 1.3 Vector2 : Location (default:(0,0)

> HTML Attribute
* label
* label_angle
* pos

> Ref HTML Attribute
* point_attr = label_angle;point_x;point_y;point_label
* short_point_attr = point_label


### Line segment
> Attributes:-
* 2.1 Vector2 : (x,y) of start point(default:(-1,0))
* 2.2 Vector2 : (x,y) of end point(default:(1,0))
* 2.3 String : Label of start point (default: '')
* 2.4 String : Label of end point (default: '') 
* 2.5 Float : Angle with x-axis(default:0)

> HTML Attribute
* start_pos
* end_pos
* start_label
* end_label
* angle

> Ref HTML Attribute
* line_seg_attr = point_attr(start);point_attr(end)
* short_line_seg_attr = angle;point_attr(start);short_point_attr(end)


### Line : LineSegment
> Attributes:-
* 3.1 int : Point Count(default:0)
* 3.2 List<Point> : Point List (point_index;short_point_attr)
* 3.3 float[-180,180] : Angle with x-axis(default:0)
* 3.4 String : Label(default:'')

> HTML Attribute
* point_count
* point_list
* angle
* label

> Ref HTML Attribute
* line_attr = label;point_count;point_index(i);point_attr(i)
* short_line_attr = angle;label;point_count;point_index(i);short_point_attr(i)


### Intersecting Lines
> Attributes:-
* 4.1 common_point
* 4.2 List<Line> : List of lines with common intersection point

> HTML Attribute
* common_point
* line_list

> Ref HTML Attribute
* intersect_line_attr = point_attr(common_point);line_index(i);line_attr(i)
* short_intersect_line_attr = point_attr(common_point);line_index(i);short_line_attr(i)



### Ray
> Attributes:-
* 5.1 Point : Start point(default:'',(0,0))
* 5.2 float[-180,180] : Angle
* 5.3 int : Point Count
* 5.4 List<Point> : Point List (point_index;short_point_attr)

> HTML Attribute
* start_point_attr
* angle
* point_count
* point_list

> Ref HTML Attribute
* ray_attr = point_attr(start);point_count;point_index(i);point_attr(i)
* short_ray_attr = angle;point_attr(start);point_count;point_index(i);short_point_attr(i)


### Opposite Rays 
> Attributes:-
* 6.1 Point : Common Endpoint(default:'',(0,0))
* 6.2 Ray : Left Ray (start_point: common_endpoint, point_count: 1, point_list: (point_index;short_point_attr), angle: 0)
* 6.3 Ray : Right Ray (start_point: common_endpoint, point_count: 1, point_list: (point_index;short_point_attr), angle: 0)
* 6.4 float[-180,180] : Angle

> HTML Attribute
* common_point_attr
* left_label
* right_label
* angle

> Ref HTML Attribute
* opp_ray_attr = point_attr(common);point_attr(left);point_attr(right)
* short_opp_ray_attr = angle;point_attr(common);short_point_attr(left);short_point_attr(right)

### Angle
> Attributes:-
* 7.1 Point : Common Endpoint(default:'',(0,0))
* 7.2 float[-180,180] : Left Angle
* 7.3 Ray : Left Ray (start_point: common_endpoint, point_count: 1, point_list: (1;left_point_attr) , angle: left_angle)
* 7.4 float[-180,180] : Right Angle
* 7.5 Ray : Right Ray (start_point: common_endpoint, point_count: 1, point_list: (2;left_point_attr), angle: right_angle)

> HTML Attribute
* common_point_attr
* left_angle
* left_point_attr
* right_angle
* right_point_attr
* angle_arc_display
* angle_degree_display
* angle_tag

> Ref HTML Attribute
* angle_attr = point_attr(common);left_angle;point_attr(left);right_angle;point_attr(right)
* short_angle_attr = point_attr(common);left_angle;short_point_attr(left);right_angle;short_point_attr(right)

### Angle Marker
> Attributes:-
* 8.1 Point : ref point
* 8.2 int : Order from x-axis
* 8.3 int : marker_count

> HTML Attributes:-
* ref_point_attr
* order
* marker_count

> Ref HTML Attribute
* short_angle_marker_attr = marker_count;order;ref_point_attr

### Line Segment Marker
> Attributes:-
* 9.1 int : line_segment_id
* 9.2 int : marker_count

> HTML attribute:-
* line_segment_id
* marker_count 

> Ref HTML Attribute:-
* short_angle_marker_attr = line_segment_id;marker_count
