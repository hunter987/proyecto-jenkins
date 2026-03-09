from typing import Any, Optional

from fastapi import HTTPException

from app.db import get_connection, query_all, query_one


def _has_fn(signature: str) -> bool:
    row = query_one(
        "SELECT to_regprocedure(%(n)s) IS NOT NULL AS ok;", {"n": signature}
    )
    return bool(row and row.get("ok"))


def list_ventas(limit: int = 200) -> list[dict[str, Any]]:
    return (
        query_all(
            """
        SELECT *
        FROM public.venta
        ORDER BY creado_en DESC, id_venta DESC
        LIMIT %(lim)s;
        """,
            {"lim": limit},
        )
        or []
    )


def get_venta(id_venta: int) -> dict[str, Any] | None:
    return query_one(
        """
        SELECT *
        FROM public.venta
        WHERE id_venta=%(id)s
        LIMIT 1;
        """,
        {"id": id_venta},
    )


def get_venta_detalle(id_venta: int) -> list[dict[str, Any]]:
    return (
        query_all(
            """
        SELECT *
        FROM public.venta_detalle
        WHERE id_venta=%(id)s
        ORDER BY id_detalle ASC;
        """,
            {"id": id_venta},
        )
        or []
    )


def confirmar_pt_out_legacy(
    id_venta: int,
    id_detalle: int,
    ubicacion: str,
    email: str,
    referencia: str,
) -> dict[str, Any]:
    fn = "public.fn_venta_confirmar_pt_out_legacy(bigint,bigint,text,text,text)"
    if not _has_fn(fn):
        raise HTTPException(
            status_code=500,
            detail="Falta public.fn_venta_confirmar_pt_out_legacy en SQL",
        )

    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "SELECT public.fn_venta_confirmar_pt_out_legacy(%s::bigint,%s::bigint,%s::text,%s::text,%s::text) AS ok;",
                (id_venta, id_detalle, ubicacion, email.strip().lower(), referencia),
            )
            row = cur.fetchone()
        conn.commit()

    return row if isinstance(row, dict) else {"ok": True, "result": row}


def marcar_pagada(
    id_venta: int, email: str, nota: Optional[str] = None
) -> dict[str, Any]:
    fn = "public.fn_venta_marcar_pagada(bigint,text,text)"
    if not _has_fn(fn):
        raise HTTPException(
            status_code=500, detail="Falta public.fn_venta_marcar_pagada en SQL"
        )

    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "SELECT public.fn_venta_marcar_pagada(%s::bigint,%s::text,%s::text) AS ok;",
                (id_venta, email.strip().lower(), nota),
            )
            row = cur.fetchone()
        conn.commit()

    return row if isinstance(row, dict) else {"ok": True, "result": row}


def set_estado(
    id_venta: int, nuevo_estado: str, email: str, nota: Optional[str] = None
) -> dict[str, Any]:
    fn = "public.fn_venta_set_estado(bigint,text,text,text)"
    if not _has_fn(fn):
        raise HTTPException(
            status_code=500, detail="Falta public.fn_venta_set_estado en SQL"
        )

    nuevo_estado = (nuevo_estado or "").strip().upper()

    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "SELECT public.fn_venta_set_estado(%s::bigint,%s::text,%s::text,%s::text) AS ok;",
                (id_venta, nuevo_estado, email.strip().lower(), nota),
            )
            row = cur.fetchone()
        conn.commit()

    return row if isinstance(row, dict) else {"ok": True, "result": row}
