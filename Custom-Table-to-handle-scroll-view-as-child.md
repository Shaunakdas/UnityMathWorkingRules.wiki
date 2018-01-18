```
Assets/Scripts/Components/ParaContentTable/
```
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
[AddComponentMenu("NGUI/Interaction/Table")]
public class CustomTable : UITable {
	protected Transform getChildTransform(Transform t){
//		if (t.gameObject.name == "CenterContentScrollViewPF") {
//			if (t.Find ("Container")!= null)
//				return t.Find ("Container");
//		}
		return t;
	}
	protected Bounds getCenterBounds(Transform t, bool considerInactive){
//		if (t.gameObject.name == "CenterContentScrollViewPF") {
//			return t.gameObject.GetComponent<UIPanel> ().;
//		}
		return NGUIMath.CalculateRelativeWidgetBounds(t, considerInactive);
	}

	protected void RepositionVariableSize (List<Transform> children)
	{
		float xOffset = 0;
		float yOffset = 0;

		int cols = columns > 0 ? children.Count / columns + 1 : 1;
		int rows = columns > 0 ? columns : children.Count;

		Bounds[,] bounds = new Bounds[cols, rows];
		Bounds[] boundsRows = new Bounds[rows];
		Bounds[] boundsCols = new Bounds[cols];

		int x = 0;
		int y = 0;

		for (int i = 0, imax = children.Count; i < imax; ++i)
		{
			Transform t = children[i];
			Transform t1 = getChildTransform(t);
//			Bounds b = NGUIMath.CalculateRelativeWidgetBounds(t1, !hideInactive);
			Bounds b = getCenterBounds(t1, !hideInactive);

			Vector3 scale = t.localScale;
			b.min = Vector3.Scale(b.min, scale);
			b.max = Vector3.Scale(b.max, scale);
			bounds[y, x] = b;

			boundsRows[x].Encapsulate(b);
			boundsCols[y].Encapsulate(b);

			if (++x >= columns && columns > 0)
			{
				x = 0;
				++y;
			}
		}

		x = 0;
		y = 0;

		Vector2 po = NGUIMath.GetPivotOffset(cellAlignment);

		for (int i = 0, imax = children.Count; i < imax; ++i)
		{
			Transform t = children[i];
			Bounds b = bounds[y, x];
			Bounds br = boundsRows[x];
			Bounds bc = boundsCols[y];

			Vector3 pos = t.localPosition;
			pos.x = xOffset + b.extents.x - b.center.x;
			pos.x -= Mathf.Lerp(0f, b.max.x - b.min.x - br.max.x + br.min.x, po.x) - padding.x;

			if (direction == Direction.Down)
			{
				pos.y = -yOffset - b.extents.y - b.center.y;
				pos.y += Mathf.Lerp(b.max.y - b.min.y - bc.max.y + bc.min.y, 0f, po.y) - padding.y;
			}
			else
			{
				pos.y = yOffset + b.extents.y - b.center.y;
				pos.y -= Mathf.Lerp(0f, b.max.y - b.min.y - bc.max.y + bc.min.y, po.y) - padding.y;
			}

			xOffset += br.size.x + padding.x * 2f;

			t.localPosition = pos;

			if (++x >= columns && columns > 0)
			{
				x = 0;
				++y;

				xOffset = 0f;
				yOffset += bc.size.y + padding.y * 2f;
			}
		}

		// Apply the origin offset
		if (pivot != UIWidget.Pivot.TopLeft)
		{
			po = NGUIMath.GetPivotOffset(pivot);

			float fx, fy;

			Bounds b = NGUIMath.CalculateRelativeWidgetBounds(transform);

			fx = Mathf.Lerp(0f, b.size.x, po.x);
			fy = Mathf.Lerp(-b.size.y, 0f, po.y);

			Transform myTrans = transform;

			for (int i = 0; i < myTrans.childCount; ++i)
			{
				Transform t = myTrans.GetChild(i);
				Transform t1 = getChildTransform(t);
				SpringPosition sp = t1.GetComponent<SpringPosition>();

				if (sp != null)
				{
					sp.enabled = false;
					sp.target.x -= fx;
					sp.target.y -= fy;
					sp.enabled = true;
				}
				else
				{
					Vector3 pos = t.localPosition;
					pos.x -= fx;
					pos.y -= fy;
					t.localPosition = pos;
				}
			}
		}
	}
	/// <summary>
	/// Recalculate the position of all elements within the table, sorting them alphabetically if necessary.
	/// </summary>

	[ContextMenu("Execute")]
	public override void Reposition ()
	{
		if (Application.isPlaying && !mInitDone && NGUITools.GetActive(this)) Init();

		mReposition = false;
		Transform myTrans = transform;
		List<Transform> ch = GetChildList();
		if (ch.Count > 0) RepositionVariableSize(ch);

		if (keepWithinPanel && mPanel != null)
		{
			mPanel.ConstrainTargetToBounds(myTrans, true);
			UIScrollView sv = mPanel.GetComponent<UIScrollView>();
			if (sv != null) sv.UpdateScrollbars(true);
		}

		if (onReposition != null)
			onReposition();
	}

}

```